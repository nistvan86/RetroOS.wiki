# iPXE Network Driver Integration

## Scope

This page investigates a native wired-Ethernet backend for RetroOS built from
selected **iPXE NIC drivers**. The integration compiles a reviewed driver
family plus its minimum support code into RetroOS and exposes only owned
Ethernet frames to the rest of the kernel.

It does not run iPXE as a second operating system and does not adopt iPXE's
TCP/IP, DHCP, HTTP, or boot-script interfaces as RetroOS APIs.

```text
selected iPXE native NIC driver + minimum support
                      |
                      v
RetroOS LinkDevice: TX/RX owned Ethernet frames
                      |
       +--------------+---------------+
       |                              |
       v                              v
RetroOS IP services             DOS packet-driver API
```

## Why iPXE

iPXE is primarily delivered as network-boot firmware, but its native PCI NIC
drivers perform ordinary driver work: PCI matching, reset, MMIO or port I/O,
DMA descriptor management, link state, and frame transmit/receive. iPXE uses
those drivers for boot protocols; RetroOS can reuse only the link-layer part.

The useful sources are selected files under iPXE's `drivers/net/` plus the
minimum `netdevice` support beneath them. They are compiled in; RetroOS does
not dynamically download or load an arbitrary driver after PCI discovery.

- [iPXE hardware-driver inventory](https://ipxe.org/appnote/hardware_drivers)
- [iPXE build targets](https://ipxe.org/appnote/buildtargets)

## Ownership and backend selection

RetroOS remains the authority that discovers PCI devices and decides which
backend owns a device. The iPXE boot-time "scan and probe everything" path is
not the integration model.

```text
RetroOS read-only PCI inventory
  |
  +-- compiled native iPXE driver matches VID:DID
  |     -> claim exactly this PCI function
  |     -> grant BAR, DMA, and IRQ capability
  |     -> invoke this one iPXE driver's probe()
  |
  +-- no native match -> report no native LinkDevice
```

No matching native driver means no iPXE probe and no NIC register, DMA, or
reset operation. This makes VID:DID matching a safe, independently testable
first step.

Only one backend may own a NIC at a time. A native driver probe may reset the
controller and enable bus mastering, so it must never run concurrently with
another controller-facing implementation.

## Existing implementation precedent: Genode `dde_ipxe`

Genode has a real iPXE device-driver environment. Its adapter is a useful
direct precedent:

1. A host platform service assigns one PCI NIC to the component.
2. The adapter constructs an iPXE `pci_device` from the supplied identity and
   resources.
3. It walks an explicit array of compiled iPXE `pci_driver` structures.
4. It compares each driver's PCI ID table with the assigned VID:DID.
5. It calls `driver->probe()` only after a match.
6. It opens the resulting iPXE `net_device`, polls it after a deferred IRQ,
   drains RX buffers, and passes frames through the host NIC API.

[Genode's matching and probe code](https://github.com/genodelabs/genode/blob/0f275e7afaab44e9a45cecd0eac0b88691278477/repos/dde_ipxe/src/lib/dde_ipxe/nic.c#L41-L129)
implements the explicit driver list and VID:DID comparison. Its
[frame adapter](https://github.com/genodelabs/genode/blob/0f275e7afaab44e9a45cecd0eac0b88691278477/repos/dde_ipxe/src/driver/nic/main.cc#L42-L100)
maps iPXE receive/transmit operations to the host's own network session.

Genode is a source-level precedent, not a copy-paste design: it assumes an
externally assigned single device and includes platform-specific shortcuts. Its
important lesson is the boundary: **the host selects and grants the device;
iPXE supplies the driver implementation.**

## Required RetroOS adaptation surface

| Area | RetroOS responsibility |
| --- | --- |
| Logging | Route iPXE diagnostics into the kernel log. |
| Allocation and locks | Provide allocation and a non-interrupt-context lock/work discipline. |
| PCI | Present one selected function's BDF, VID:DID, class, and controlled configuration access. |
| BAR access | Map only a BAR granted to the selected driver; never expose unrestricted physical memory. |
| DMA | Allocate bounded, aligned, device-visible buffers and translate only those buffers to DMA addresses. |
| Time/work | Supply monotonic ticks, delays, and deferred work driven by RetroOS. |
| IRQ | Route the claimed line/MSI source to RetroOS; the top half queues an event only. |
| Frame exchange | Copy or transfer ownership only through a Rust `LinkDevice` boundary. |

Genode's shim has equivalents for MMIO, PCI access, DMA-address translation,
and IRQ delivery. Its
[DMA/IRQ bridge](https://github.com/genodelabs/genode/blob/0f275e7afaab44e9a45cecd0eac0b88691278477/repos/dde_ipxe/src/lib/dde_ipxe/dde_support.cc#L154-L344)
is evidence for the shape of those adapters.

## RetroOS lifecycle placement

The backend belongs in ring 1 during `kernel::startup()`, before `run()`
creates DOS or Linux programs. The natural position is after platform facts,
filesystem setup, and `CONFIG.SYS` policy are available, but before the DOS
template and application launch.

```text
arch-metal boot: paging, IDT, generic IRQ machinery
                 -> enter ring 1

kernel startup:  disks -> platform facts -> mounts -> CONFIG.SYS
                 -> iPXE backend selection and initialization
                 -> remaining device policy -> DOS template -> run()
```

The architecture IRQ top half acknowledges and queues a typed event only. The
ring-1 hardware-event dispatcher consumes the selected NIC event, calls the
iPXE driver's deferred poll routine, drains RX frames, and re-arms the line.
Probe, allocation, and guest callbacks must never run in interrupt context.

## Incremental implementation plan

1. Add a RetroOS-owned read-only PCI inventory: BDF, VID:DID, class,
   revision, BAR metadata, and interrupt routing.
2. Add a freestanding C island with logging and read-only PCI callbacks. It
   identifies the selected NIC without importing iPXE code.
3. Link selected iPXE driver registration/PCI-ID tables and exercise matching
   only. Do not call `probe()`.
4. Add a device-claim object. Let the matched driver map one BAR and read
   harmless status registers; do not yet enable DMA, reset, or IRQ.
5. Add bounded DMA allocation and verify address, alignment, and lifetime.
6. Permit controlled driver probe and obtain the NIC MAC address.
7. Prove one raw Ethernet TX frame in polling mode with an external packet
   capture.
8. Add RX queue draining and deferred IRQ-to-event delivery, then expose the
   stable `LinkDevice`.
9. Build ARP/IP/DHCP/DNS, DOS `INT 60h` packet-driver delivery, and
   Linux-personality sockets only above `LinkDevice`.

## Candidate initial hardware

The design is driver-family based, not board-name based. Current candidates:

| System | Controller family | Native iPXE outlook |
| --- | --- | --- |
| Intel D945GSEJT | Realtek RTL8111D (`10ec:8168`) | `realtek.c` candidate; strong first target. |
| VXL TC3200 | Realtek RTL8100B (`10ec:8139`) | Same iPXE Realtek family; useful legacy validation. |
| ABIT NV8 | NVIDIA nForce4 integrated MAC | `forcedeth.c` candidate; separate driver family. |
| ASRock X670E Pro RS | Realtek RTL8125BG (`10ec:8125`) | Not in iPXE's published native inventory; unsupported-controller test case. |

Always collect the actual PCI IDs before enabling a driver; board revisions,
add-in NICs, and firmware settings can change the observed function.

## Safety rules

- RetroOS owns enumeration, selection, BAR mapping, DMA allocation, and IRQ
  routing.
- An iPXE driver receives capabilities for one claimed function only.
- No driver probe occurs when the compiled PCI ID table does not match.
- Device IRQ top halves enqueue; ring-1 deferred work polls and acknowledges.
- Imported iPXE code requires a deliberate GPL-2.0 licensing review before
  distribution with RetroOS.
