# iPXE Network Driver Integration

## Scope

This page investigates a native wired-Ethernet backend for RetroOS built from
selected **iPXE NIC drivers**. The integration compiles a reviewed driver
family plus its minimum support code into RetroOS and exposes only owned
Ethernet frames to the rest of the kernel.

It does not run iPXE as a second operating system and does not adopt iPXE's
ARP, IP, DHCP, TCP, HTTP, PXE/EFI, or boot-script interfaces as RetroOS APIs.

```text
selected iPXE native NIC driver + required driver substrate
                      |
                      v
RetroOS LinkDevice: TX/RX owned Ethernet frames
                      |
       +--------------+--------------+---------------------+
       |              |              |                     |
       v              v              v                     v
RetroOS IP services  DOS IPX INT 7Ah  optional DOS INT 60h  raw diagnostics
  (smoltcp)                              packet-driver API
```

## Execution targets and transport parity

The network services and DOS compatibility behavior are shared, but their
lowest-level transport is selected by the execution target:

```text
arch-metal:
selected iPXE NIC -> LinkDevice/L2 -> smoltcp -> UDP transport / SocketHooks

arch-interp:
host UdpSocket -> IPXNET UDP transport
host TCP/UDP sockets -> SocketHooks
```

`arch-interp` is an ordinary host application, not a simulated PCI machine. It
does not link iPXE, probe a physical NIC, or acquire a RetroOS-owned MAC or IP
address. The host operating system owns those resources. A future explicit TAP
backend may expose a hosted `LinkDevice` for raw-Ethernet parity testing, but
it is not the default hosted networking path.

The DOS IPX core must depend on a small, transport-neutral nonblocking UDP
seam for IPXNET. `arch-interp` implements it with host `UdpSocket`s; the metal
implementation will use smoltcp. Direct IPX Ethernet is a separate, later
metal transport beneath the same IPX core.

## Why iPXE

iPXE is primarily delivered as network-boot firmware, but its native PCI NIC
drivers perform ordinary driver work: PCI matching, reset, MMIO or port I/O,
DMA descriptor management, link state, and frame transmit/receive. iPXE uses
those drivers for boot protocols; RetroOS can reuse only the link-layer part.

The useful sources are selected files under iPXE's `drivers/net/` plus the
minimum iPXE-compatible *driver substrate* beneath them. This includes the
packet-buffer and `net_device` lifecycle that an unmodified iPXE driver calls:
device allocation/registration, open/close, deferred poll, RX delivery, and TX
completion. It also includes the platform callbacks needed for PCI, BAR access,
DMA, time, allocation, and IRQs.

That substrate is not iPXE's network or boot stack. RetroOS drains its RX
queue and supplies TX buffers at the `LinkDevice` boundary; its own services
own Ethernet policy, ARP, DHCP, IP, TCP, and higher protocols. The selected
sources are compiled in; RetroOS does not dynamically download or load an
arbitrary driver after PCI discovery.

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

## Concurrent personality networking on arch-metal

The native iPXE backend owns the physical NIC even when more than one RetroOS
personality uses networking. It exposes one or more *virtual Ethernet ports*,
not direct controller access, to the EFI and DOS personalities.

```text
physical NIC <- selected iPXE driver <- RetroOS L2 mapper
                                           |
                          +----------------+----------------+
                          |                                 |
                          v                                 v
                 EFI virtual Ethernet port         DOS virtual Ethernet port
                    EFI TCP/IP + DHCP                 DOS TCP/IP + DHCP
```

Here “L2” means Ethernet layer 2, not a second TCP/IP stack. The mapper owns
the physical TX queue and, outside interrupt context, maps frames as follows:

- Transmit: accept a frame only from a registered virtual port, validate or
  install that port's source MAC address, then serialize it to the one
  physical NIC.
- Receive unicast: route it by destination MAC to its virtual port.
- Receive broadcast and subscribed multicast: copy or share it to every
  eligible port. This includes ARP and DHCP broadcasts.
- Keep iPXE-owned RX-buffer lifetime separate from personality queues; copy a
  frame when the driver may reclaim its buffer after polling.

This boundary deliberately does not parse or arbitrate IP, TCP, UDP, DHCP, or
ARP. Consequently, independently active EFI and DOS TCP/IP stacks need
distinct virtual MAC addresses. Each can run DHCP and ordinarily receives its
own lease/IP address.

The factory MAC is not discarded. A conservative initial policy is to assign
it to the primary virtual port and allocate a stable, locally administered,
unicast MAC to a second port, derived from the factory MAC plus a
personality-specific value. The driver should program both receive filters
when supported; otherwise it may use promiscuous reception and filter in
RetroOS. Locally administered MAC addresses can theoretically collide, so the
values must be configurable and concurrent multi-port networking should be
opt-in. Networks with port-security restrictions can instead use one active
port and the factory MAC only.

The first milestone remains one virtual port using the factory MAC. Add the
L2 mapper and a second port only after single-port RX/TX is reliable. This
keeps the initial iPXE driver integration independent of simultaneous-stack
policy.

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
| iPXE netdevice/I/O buffers | Implement only the allocation, registration, poll, RX-queue, TX-completion, and buffer-ownership semantics required by the selected drivers. |
| Frame exchange | Copy or transfer ownership only through a Rust `LinkDevice` boundary. |

Genode's shim has equivalents for MMIO, PCI access, DMA-address translation,
and IRQ delivery. Its
[DMA/IRQ bridge](https://github.com/genodelabs/genode/blob/0f275e7afaab44e9a45cecd0eac0b88691278477/repos/dde_ipxe/src/lib/dde_ipxe/dde_support.cc#L154-L344)
is evidence for the shape of those adapters.

## arch-metal lifecycle placement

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

### Boot configuration and network mounts

The placement above is correct for a persisted disk installation: RetroOS
mounts its local filesystem, reads the network policy from it, then brings up
the selected iPXE-backed `LinkDevice` and any optional network mounts or remote
logging.

A PXE-booted RetroOS may instead need networking before a filesystem can be
mounted. GRUB can pass a small, authenticated boot manifest as a multiboot
module or command-line configuration. It contains the NIC-selection policy and
either DHCP or static addressing plus the remote filesystem endpoint. In that
case the order is:

```text
GRUB boot configuration -> iPXE LinkDevice -> link/DHCP or static IP
                        -> network filesystem mount -> normal startup
```

Both paths use the same iPXE Ethernet backend; only the source and required
time of the policy differs. A network-root configuration must include bounded
link/DHCP/server timeouts and an explicit failure or local-disk fallback
policy. It must not rely on credentials, DNS data, or driver policy stored
only on the filesystem it is trying to mount.

## arch-metal TCP/IP service: smoltcp candidate

iPXE remains the Ethernet driver only. On `arch-metal`, a kernel-owned `no_std`
TCP/IP service, initially evaluated with smoltcp, sits above `LinkDevice` and
is driven by the deferred NIC poll path plus timers. It owns ARP, DHCP, IP,
UDP, and TCP for the system network identity.

On metal this service provides UDP syslog, adapts smoltcp sockets to RetroOS
`SocketHooks` for Linux-personality sockets, and implements IPXNET's internal
UDP transport. On `arch-interp`, `SocketHooks` remains backed by direct host
sockets and the IPXNET UDP seam uses host `UdpSocket`s. Neither the Linux ABI
nor DOS IPX receives direct NIC access.

## DOS networking: IPX first, packet driver optional

The primary DOS-game compatibility surface is a kernel-provided IPX API at
`INT 7Ah`, not the packet-driver API. RetroOS installs the vector as part of
the DOS personality; no guest `CONFIG.SYS`, `IPX.COM`, ODI, or NIC driver may
own the controller. Implement the asynchronous ECB operations needed by games
(open socket, send, listen, cancel, local/internetwork address) through the
deferred DOS event path, never from the NIC IRQ top half. Add SPX only if a
tested game needs it.

The IPX core has two mutually exclusive transports. The default is target
specific:

```text
arch-metal default:  INT 7Ah IPX -> raw IPX Ethernet frames -> local LAN
arch-metal CONNECT:  INT 7Ah IPX -> IPX packet in smoltcp UDP -> tunnel peer
arch-metal DISCONNECT: return to direct local-LAN IPX

arch-interp default: INT 7Ah IPX -> IPX packet in host UDP -> tunnel peer
arch-interp DISCONNECT: disable the tunnel; direct LAN awaits an explicit TAP backend
```

The direct LAN mode is an `arch-metal` follow-on. It must preserve the
configured IPX Ethernet encapsulation. Start with Ethernet II (`0x8137`), then
add the historical 802.2, SNAP, and Novell raw 802.3 forms through the raw-L2
demultiplexer; they must not be handed to smoltcp as IP traffic.

Ship a small `IPXNET.COM` control utility, modelled on DOSBox's familiar
commands: `STATUS`, `CONNECT <host> [port]`, `DISCONNECT`, `STARTSERVER`,
`STOPSERVER`, and `PING`. It uses a RetroOS-private DOS control interface
(device IOCTL or reserved `INT 2Fh` multiplex), not the standard packet-driver
interrupt. The kernel validates a new peer/room token, creates or updates the
active UDP transport, performs keepalive/handshake work, and atomically
switches the IPX transport in deferred context. The active transport is a host
`UdpSocket` on `arch-interp` and a smoltcp UDP socket on metal. A tunnel server
can run on one RetroOS machine, so two-player Internet play needs no separate
relay host; a public relay remains useful for rooms and NAT-friendly
multi-player games.

For compatibility with existing DOSBox sessions, prefer the DOSBox IPXNET UDP
wire protocol and its server/client model over a new RetroOS-only tunnel
format. The tunnel carries the inner IPX packet, not the physical Ethernet
frame. It gives each peer a stable virtual IPX node identity. On metal it uses
the kernel's smoltcp address, route, and physical NIC MAC; on hosted it uses
the host operating system's UDP endpoint and network identity.

The standard `INT 60h` packet-driver facade is a later, optional service for
DOS TCP/IP programs. It is not needed by IPX games. Its `AH=02h` `access_type`
registration is the lazy activation point: only on the first successful
registration does RetroOS create the packet-driver virtual L2 port, install
its RX type subscription, and return a handle. When the last `release_type`
handle closes, it removes that subscription and quiesces the port. Discovery
calls alone create no separate network identity.

MAC policy is role-based and stable on `arch-metal`. The canonical system port
retains the factory MAC and is used by smoltcp, syslog, WebDAV, Linux sockets,
and direct LAN IPX. A lazily activated packet-driver port receives a
configurable, locally-administered unicast MAC deterministically derived from
the factory MAC plus the `packet-driver` role; it must not be randomized on
each use. This lets a later DOS TCP/IP stack run DHCP independently. Direct
IPX needs no second MAC, and tunnel-mode IPX uses its virtual IPX node rather
than a physical Ethernet identity. Guest packet-driver `reset_interface` must
never reset the real NIC, and arbitrary guest `set_address` calls must be
rejected. Hosted IPXNET has no RetroOS-owned Ethernet identity or packet-driver
port unless an explicit future TAP backend is selected.

## WebDAV network filesystem follow-on

WebDAV is a file-level client above the kernel TCP-provider seam, not an iPXE
or smoltcp feature. It uses smoltcp on metal and direct host sockets on
`arch-interp`. A `WebDavFs` implements the VFS `Filesystem` trait:
`PROPFIND` supplies metadata and directory listings, while `GET` with HTTP
`Range` supplies `read(handle, offset, ...)` on demand. A bounded range cache
and limited read-ahead avoid whole-file downloads, so games can run directly
from a read-only share.

Mount it at `net/`, then extend the DOS DFS drive map/current-directory table
to expose `N:`. Normal DOS `INT 21h` open, read, seek, find, and exec calls
then work without a guest packet driver or redirector. Begin read-only,
provide synthetic but consistent DOS capacity, and handle network loss as a
normal I/O failure. `INT 13h` raw-sector clients are outside this model.

For development, Python WsgiDAV can serve a normal game directory plus a
custom virtual provider for generated files, range/EOF errors, delay injection,
and diagnostics. Require `206 Partial Content` and a valid `Content-Range` on
range reads. The `no_std` + `alloc` Rust `io_webdav` coroutine client is a
candidate; validate it in a minimal RetroOS/Bazel build before adopting it.

## Incremental implementation plan

### Hosted IPXNET first

1. Define a kernel-owned IPX core and a small transport-neutral, nonblocking
   UDP seam. Keep its packet framing, peer state, keepalive, and
   DOSBox-compatible IPXNET wire handling independent of `arch-interp` and
   smoltcp.
2. Extend `arch-interp` with a host `UdpSocket` implementation of that seam;
   use nonblocking receive and queue completed DOS ECBs through the normal
   deferred event path.
3. Add the DOS `INT 7Ah` IPX service and `IPXNET.COM` control utility with
   hosted UDP as the initial default. Test two hosted instances over loopback,
   then a hosted instance against a compatible tunnel peer.

### arch-metal native NIC continuation

4. Add a RetroOS-owned read-only PCI inventory: BDF, VID:DID, class,
   revision, BAR metadata, and interrupt routing.
5. Add a freestanding C island with logging and read-only PCI callbacks. It
   identifies the selected NIC without importing iPXE code.
6. Link selected iPXE driver registration/PCI-ID tables and exercise matching
   only. Do not call `probe()`.
7. Add a device-claim object. Let the matched driver map one BAR and read
   harmless status registers; do not yet enable DMA, reset, or IRQ.
8. Add bounded DMA allocation and verify address, alignment, and lifetime.
9. Permit controlled driver probe and obtain the NIC MAC address.
10. Prove one raw Ethernet TX frame in polling mode with an external packet
   capture.
11. Add RX queue draining and deferred IRQ-to-event delivery, then expose a
   stable single-port `LinkDevice` using the factory MAC.
12. Evaluate smoltcp as the metal `no_std` TCP/IP service; add UDP syslog,
    implement `SocketHooks` for Linux-personality sockets above `LinkDevice`,
    and implement the same IPXNET UDP seam used by hosted.
13. Attach the existing IPX core to the metal UDP seam. The hosted and metal
    paths must interoperate without a DOS-visible transport difference.
14. Add direct Ethernet II LAN IPX as the second metal IPX transport.
15. Add the RetroOS L2 mapper: virtual-port RX queues, serialized TX, MAC
   validation, broadcast/multicast fan-out, and an opt-in second locally
   administered MAC for concurrent personality networking.
16. Add the read-only WebDAV `Filesystem` client and expose it as DOS `N:`.
17. Optionally add the lazy `INT 60h` packet-driver facade for DOS TCP/IP
   software; it must not be a prerequisite for IPX games.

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
- `arch-interp` must not probe or expose a physical PCI NIC. Hosted UDP uses
  host-owned sockets; raw Ethernet is permitted only through an explicit future
  TAP backend.
- Imported iPXE code requires a deliberate GPL-2.0 licensing review before
  distribution with RetroOS.
