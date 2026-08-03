# RetroOS Architecture Q&A

This document records selected questions and answers about RetroOS. Entries are
added only when explicitly requested.

---

**Q:** Could you help me understand RetroOS's project architecture? RetroOS has a unified kernel and supports DOS and Linux personalities, and also has ring 0 and ring 1 kernel levels. I'm not familiar with low-level hardware coding, so I need a bootstrap-style introduction. How does the system boot? How is hardware initialized? Are there device drivers or dynamically loadable modules? Is there any similarity in design to Linux?

**A:**

RetroOS is one operating-system kernel with two compatibility personalities:

```text
DOS programs (.COM, DOS .EXE, DPMI) -> DOS/DPMI personality
Linux ELF programs (32-/64-bit)     -> partial Linux personality
                                           |
                                   shared kernel policy
                          scheduler, processes, VFS, executable loading,
                          console, sound, and device policy
                                           |
                                    arch-abi contract
                                /                    \
                       arch-metal                 arch-interp
                    physical x86 hardware     Unicorn/TCG or KVM
```

RetroOS does not boot a DOS or Linux kernel alongside its own. Instead, it
implements interfaces those applications expect. The DOS personality supplies a
virtual PC-like environment: BIOS interrupts, VM86, DPMI, virtual PIC/PIT/DMA,
keyboard, VGA, and Sound Blaster behavior. The Linux personality implements a
partial Linux system-call ABI for selected programs; it is not a complete Linux
implementation.

### Privilege levels

On x86, lower-numbered rings have more privilege:

| Ring | RetroOS role | Responsibility |
| --- | --- | --- |
| 0 | `arch-metal` | Paging, interrupts, CPU mode changes, descriptor tables, and the small trusted architecture layer. |
| 1 | Main kernel | Scheduling, filesystems, program loading, personality logic, device policy, and some direct port-I/O paths. |
| 3 | Applications | DOS and Linux user programs. |

Ring 3 is protected from supervisor memory. Ring 1 and ring 0 are not separated
by a CPU memory boundary, by design: the intended separation is the safe Rust
`arch-abi` interface. That boundary is still being completed in the current
implementation; some kernel hardware-facing paths remain `unsafe`.

The intended boundary is primarily about keeping unsafe, hardware-specific
machinery small and auditable. It does not currently mean that every hardware
register access must trap from ring 1 into ring 0: some ring-1 kernel paths
intentionally perform port I/O through an injected backend interface.

### What the unified kernel means

The shared kernel is written against the `Arch` interface. It can be linked to:

- `arch-metal`, which uses real x86 CPU instructions, page tables, traps, port
  I/O, and MMIO; or
- `arch-interp`, which implements the same contract in a normal host process
  with Unicorn/TCG or KVM.

Its central loop is:

```text
select runnable thread
-> run its user CPU state
-> stop for syscall, interrupt, fault, port I/O, or timer
-> personality interprets the event
-> scheduler decides what runs next
```

### Boot sequence

There are two main bare-metal paths.

1. Legacy BIOS/disk-image boot:

   ```text
   BIOS -> 512-byte MBR assembly stub -> Rust protected-mode bootloader
        -> load kernel.elf from a TAR partition -> pass memory map -> kernel
   ```

   The loader enables the historical A20 address line, reads the kernel through
   BIOS disk services, loads its ELF segments, and hands a Multiboot-style memory
   map to the kernel.

2. Modern UEFI boot:

   ```text
   UEFI firmware -> installed GRUB -> multiboot kernel.elf -> RetroOS kernel
   ```

   GRUB can also provide a GOP framebuffer for the console.

After entering the kernel, RetroOS sets up paging, descriptor/interrupt tables,
physical-memory management, a heap, a framebuffer console when available, and
timer/interrupt handling. It then enters ring 1, probes disks and the platform,
mounts filesystems, initializes device policy and threads, and launches DN (the
bundled DOS shell/file manager) unless booted with a direct command.

### Hardware and drivers

RetroOS has built-in drivers, including ATA and NVMe storage, PCI discovery,
i8042 and xHCI USB keyboard support, PIC/PIT/APIC interrupt and timer support,
VGA/GOP display paths, Sound Blaster behavior, AC'97, Intel HDA, and ext4
filesystem support.

Drivers are intended to report hardware facts through common services rather
than decide policy. For example, ATA and NVMe devices implement the common
block-device interface; startup decides which discovered partitions become the
root filesystem and which are mounted elsewhere.

### Dynamically loadable modules

There is no Linux-style dynamically loadable kernel-module system at present.
Drivers and personalities are compiled and linked into each final product. Bazel
can build the same kernel code as a bare-metal kernel ELF, a hosted interpreter
program, a KVM-hosted program, or the windowed `retroos-play` frontend.

### Similarity to Linux

RetroOS shares several broad operating-system ideas with Linux: protected user
address spaces, processes and threads, virtual memory, ELF loading, a VFS,
filesystems, pipes, device drivers, interrupts, and system calls.

It differs in key ways: it is not derived from Linux; its Linux personality is a
partial compatibility layer rather than Linux itself; most policy code runs at
ring 1; it also supports a DOS VM86/DPMI personality; it can run the same kernel
policy code over physical hardware or a hosted emulation backend; and it does
not currently load kernel modules dynamically.

### Source pointers

- [Project overview](https://github.com/nistvan86/RetroOS/blob/master/README.md)
- [Detailed architecture](https://github.com/nistvan86/RetroOS/blob/master/DESIGN.md)
- [Codebase explanation](https://github.com/nistvan86/RetroOS/blob/master/EXPLANATION.md)
- [Real-machine boot instructions](https://github.com/nistvan86/RetroOS/blob/master/BOOTING.md)
- [Architecture contract](https://github.com/nistvan86/RetroOS/blob/master/arch-abi/src/arch.rs)
- [Kernel startup](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/startup.rs)

---

**Q:** If ring 0 is meant to handle the actual hardware, does some ring-1 code bypass that boundary and talk to hardware directly? How severe is that currently?

**A:**

Partly. The intended architecture is that the ring-1 kernel uses a small,
safe `arch-abi` interface, while `arch` owns the unsafe and
hardware-specific implementation. That boundary is not fully enforced yet.

Some ring-1 code reaches hardware through an injected `PortIo` table. Its
functions ultimately map to real x86 `IN`/`OUT` instructions on metal and to
the interpreter's simulated port bus when hosted. ATA, PCI configuration,
serial host-filesystem support, and parts of platform probing use this route.
This is an ambient capability: code that can call the table can address hardware
ports without holding a narrow device-specific object.

More importantly for Rust safety, some device drivers in the `kernel` crate
perform raw MMIO and DMA-buffer operations with `unsafe` volatile pointers.
The NVMe, AC'97, HDA, PCI, and xHCI areas are the principal examples named by
the project.

This is a substantial architectural and reliability concern, because it makes
the kernel crate part of the trusted unsafe surface. A driver bug can issue a
bad device command, use an incorrect MMIO address, mishandle DMA-visible memory,
or hang a device. It is not, by itself, a direct ring-3 escape: user programs
remain unable to address supervisor pages or invoke kernel driver internals.

The distinction matters: the project does intentionally permit some ring-1
port I/O, so it is not accurate to say ring 0 alone interacts with hardware.
The unfinished goal is to remove unsafe raw hardware access from kernel policy,
or put it behind safe, auditable capabilities.

---

**Q:** Can you show a concrete example of the boundary issue: how it is now, and how it should be?

**A:**

ATA/IDE storage is a simple example of the current port-I/O pattern. The
ring-1 driver imports globally injected functions:

```rust
// kernel/src/kernel/drivers/hdd.rs
use crate::kernel::portio::{inb, insw, outb, outsw};

fn issue(&self, lba: u32, batch: u32, command: u8) {
    outb(self.base + reg::SECTOR_COUNT, batch as u8);
    outb(self.base + reg::LBA_0_7, lba as u8);
    // ...
    outb(self.base + reg::COMMAND, command);
}
```

The `outb` call writes a byte to an ATA controller register. The backing
function is installed at boot: it becomes real hardware I/O for `arch-metal`
or simulated I/O for `arch-interp`. The driver is therefore backend-adapted,
but it uses a global broad port-I/O facility rather than a narrowly scoped
device capability.

```text
current:  ring-1 ATA driver -> global PortIo hooks -> metal I/O or emulated I/O
```

The more serious version is NVMe: its ring-1 driver directly uses `unsafe`
volatile reads and writes against a mapped PCIe controller register window.

A stricter future split could provide a backend-neutral safe `Disk` capability
to the kernel. The metal backend would own the ATA/NVMe hardware driver, and
the interpreter backend would own its disk equivalent:

```text
ring-1 VFS/startup -> safe Disk read/write/capacity interface
                    -> backend-owned ATA or NVMe implementation
                    -> physical ports/MMIO/DMA, or emulated device
```

The kernel would still decide mount policy, partition selection, and the
real-hardware RAM write overlay, but it would not hold raw port functions or
MMIO pointers.

This is an illustrative stricter split, not a fully committed plan for ATA.
The current roadmap explicitly targets the unsafe MMIO-oriented drivers rather
than promising to remove every ring-1 `PortIo` call.

---

**Q:** Are these refactors and the stronger abstraction mentioned in a roadmap?

**A:**

Yes. The architecture roadmap explicitly says to make the kernel crate compile
with `#![forbid(unsafe_code)]` by moving the metal device drivers
`nvme`, `ac97`, `hda`, `pci`, and `xhci`, plus `heap` and `stacktrace`, below
the `arch` boundary or behind safe capabilities. It also calls for keeping
`arch`'s unsafe surface small and audited.

The same intent appears in the design document: raw MMIO/port-I/O code that
requires `unsafe` belongs below `arch`, while kernel policy should stay safe.
The code review records related prerequisite work: make safe `Arch` methods
actually sound, enable `#![forbid(unsafe_code)]`, and move backend globals into
real `Metal` and `Interp` state.

There is an important limit to this commitment. The roadmap does not name ATA
or promise to eliminate the injected `PortIo` table. The block-layer design
explicitly treats that table as a separate concern, and the TODO list states
that the ring-1 kernel presently performs direct port I/O under its I/O
permission model. Therefore the documented target is not necessarily a
ring-0 trap for every register access; it is a safe, narrow, audited boundary
with unsafe hardware mechanisms confined below it.

### Source pointers for these follow-ups

- [Architecture roadmap](https://github.com/nistvan86/RetroOS/blob/master/ROADMAP.md)
- [Future architecture work](https://github.com/nistvan86/RetroOS/blob/master/OUTLOOK.md)
- [Boundary design and open work](https://github.com/nistvan86/RetroOS/blob/master/DESIGN.md)
- [Safety review](https://github.com/nistvan86/RetroOS/blob/master/CODE_REVIEW.md)
- [ATA driver](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/drivers/hdd.rs)
- [Injected port-I/O interface](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/portio.rs)
- [NVMe MMIO driver](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/drivers/nvme.rs)
- [Block-layer design](https://github.com/nistvan86/RetroOS/blob/master/BLOCK_LAYER_DESIGN.md)
- [I/O permission TODO](https://github.com/nistvan86/RetroOS/blob/master/TODO.md)

---

**Q:** Can you create an overview of how these traps work, tracing the direct VGA-port and DOS file-read examples?

**A:**

A trap is the CPU stopping a DOS program and transferring control to RetroOS
because the program requested a service or attempted a protected operation.

```text
DOS program runs at ring 3
        |
        | normal instruction allowed by hardware?
        |------------------------ yes -> execute it directly
        |
        no / software interrupt
        v
ring-0 trap entry saves CPU state
        |
        v
arch converts the cause into a KernelEvent
        |
        v
ring-1 DOS personality interprets the event
        |
        v
arch resumes the DOS program
```

The architecture layer reports events such as `SoftInt(0x21)`, `In`, `Out`,
`Irq`, `PageFault`, and `Exception`. The metal trap handler converts x86 trap
vectors into these common events.

### Trace 1: Direct VGA port write

For a foreground DOS program on a real VGA-passthrough machine:

```asm
mov dx, 03C4h       ; VGA Sequencer Index port
mov al, 04h
out dx, al
```

the path is:

```text
DOS program at ring 3
-> CPU checks the TSS I/O-permission bitmap
-> port is allowed
-> OUT 0x3C4 executes
-> real VGA controller receives the write
-> next DOS instruction
```

This fast path has no trap, no DOS interrupt, and no RetroOS handler on each
write. RetroOS set the port permission earlier when it scheduled the focused
DOS task.

If the port is closed—for example, on QEMU or when RetroOS must emulate or
track it—the path instead is:

```text
DOS program at ring 3
-> OUT to a closed port
-> CPU raises #GP
-> ring-0 trap handler / instruction monitor decodes the instruction
-> KernelEvent::Out { port, size }
-> ring-1 DOS virtual-machine code updates an emulated device
-> DOS program resumes
```

The open-port policy applies to selected VGA and sound hardware windows;
closed ports such as PIC and keyboard ports can be virtualized safely.

### Trace 2: DOS INT 21h file read

A DOS program can read an already-open file with:

```asm
mov ah, 3Fh          ; DOS read-file service
mov bx, handle
mov cx, byte_count
mov dx, buffer
int 21h
```

For a file on an ext4 filesystem backed by a physical ATA disk, the request
travels through these layers:

```text
DOS program
-> INT 21h
-> ring-0 IDT/trap entry saves state and reports SoftInt(0x21)
-> ring-1 DOS personality dispatches AH=3Fh
-> RetroOS VFS resolves the DOS file handle
-> ext4 adapter resolves file blocks
-> ext4 block callback asks a bounded Volume for sectors
-> ATA driver programs the controller and reads sectors
-> physical ATA controller -> physical disk
```

The data then returns through the same layers, and RetroOS copies it into the
DOS program's buffer.

The final step is conditional: embedded bootfs, hostfs, NVMe, and the hosted
interpreter each replace the physical-ATA tail with their own backing store.
Also, today the ATA driver's final controller I/O uses the ring-1 `PortIo`
path, so this deeply layered DOS request does not necessarily make one final
ring-1-to-ring-0 transition.

### Source pointers

- [Kernel event types](https://github.com/nistvan86/RetroOS/blob/master/arch-abi/src/lib.rs)
- [Trap dispatch](https://github.com/nistvan86/RetroOS/blob/master/arch-metal/src/traps.rs)
- [I/O policy](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/io_policy.rs)
- [Port emulation](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/dos/machine/mod.rs)
- [DOS file read](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/dos/dos.rs)
- [VFS and ext4 bridge](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/vfs.rs)
- [ATA driver](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/drivers/hdd.rs)

---

**Q:** Is the DOS ABI essentially a virtual x86 environment, with the amount of virtualization versus bare-metal access depending on configuration? Is that created when RetroOS runs a DOS executable? What is initialized, and what is the machine state when the program starts?

**A:**

Yes. RetroOS creates the DOS environment per DOS program rather than running one
permanent DOS machine for the entire OS. Program format detection selects the
personality:

```text
ELF file     -> Linux personality
.COM / MZ EXE -> create a DOS thread and DOS environment
```

The launch sequence is:

```text
load executable bytes
-> create a new thread with an empty user address space
-> build its DOS/VM86 environment
-> load .COM or MZ .EXE code
-> initialize VM86 registers
-> apply its hardware-port policy
-> enter the normal kernel event loop
-> arch resumes the program at its initial CS:IP
```

### Per-program state

The DOS thread gets its own low-memory view:

```text
0x00000-0x00FFF  private interrupt-vector table and BIOS data
0x01000-0x9FFFF  conventional DOS memory, demand-zeroed initially
0xA0000-0xBFFFF  VGA graphics/text aperture
0xC0000-0xFFFFF  ROM / BIOS area, generally read-only
```

The private first page means one DOS program can change its interrupt vectors
without changing another program's vectors. With real legacy VGA, the VGA
aperture can reach the card. With UEFI/no usable legacy VGA or hosted graphics,
RetroOS instead backs the graphics window with RAM and renders the virtual VGA
state to the framebuffer/window.

RetroOS also builds a per-thread `DosState` containing virtual PIC, PIT,
keyboard, RTC, VGA, DMA, Sound Blaster/GUS/MPU/PC-speaker state, plus DOS
process state such as the PSP, handles, DTA, heap/MCB chain, current directory,
and environment. DPMI/LDT support is prepared but DPMI itself starts inactive.

### DOS API and executable setup

RetroOS writes stub code and configures the program's IVT so DOS and BIOS
interrupts it owns—such as `INT 21h`—reach its dispatchers. Native BIOS services
can remain available on legacy systems; a substitute Rust BIOS is installed on
hosted or no-ROM systems.

It constructs the DOS structures expected by the executable: an environment
block, PSP, memory-control-block chain, standard handles, and command-line
tail. A `.COM` is loaded at `PSP:0100h`; an MZ `.EXE` is parsed, allocated,
relocated, and given the entry stack specified by its header. Environment values
such as `BLASTER` and `ULTRASND` configure the virtual or permitted sound devices
visible to that program.

### State at the first instruction

Every DOS program starts in VM86 mode, including programs that later request
DPMI. Its initial state is conceptually:

```text
CPU:       ring-3 VM86 at the program's CS:IP, with its SS:SP
Memory:    private DOS low-memory world, program, PSP, environment, VGA aperture
DOS API:   IVT entries lead to RetroOS stubs or compatible BIOS services
Devices:   virtual PC devices exist; selected physical port windows may be open
Kernel:    owns paging, interrupts, scheduling, and the TSS I/O bitmap
```

VM86 preserves the real-mode DOS programming model while keeping RetroOS in
control of memory mappings and I/O permissions. A DOS extender can later ask
for DPMI and transition the same thread to 32-bit protected-mode execution.

### Source pointers

- [DOS initial-program loader](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/dos/mod.rs)
- [DOS state and virtual PC machine](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/dos/mod.rs)
- [DOS IVT setup and program loading](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/dos/dos.rs)
- [Low-memory mapping](https://github.com/nistvan86/RetroOS/blob/master/arch-metal/src/paging2.rs)

---

**Q:** What is DPMI in a nutshell? Is it the DOS/4GW-style message seen before old DOS games, and what is its purpose?

**A:**

DPMI means *DOS Protected Mode Interface*. It is a standard software interface
that lets a DOS program begin in the old 16-bit DOS environment, then run most
of its application code in 16- or 32-bit protected mode while retaining
controlled access to DOS and BIOS-compatible services.

```text
Plain DOS program: 16-bit code, conventional memory, segment:offset addressing
DPMI program:      starts under DOS -> enters protected mode -> uses more memory
                   and simpler 32-bit execution -> returns to DOS/BIOS services
                   through the DPMI host when necessary
```

The familiar DOS/4GW banner comes from a DOS extender/runtime. DPMI is the
interface/specification; DOS/4GW is a well-known extender that uses this kind
of model to run 32-bit DOS games. Other extenders include DOS/32A and CWSDPMI.

DPMI existed to give late DOS software 32-bit registers and instructions, a
flat/easier memory model, memory beyond conventional DOS limits, protected-mode
exception handling, and compatibility access to DOS services such as file I/O.
RetroOS acts as the DPMI host: a DOS thread starts in VM86, requests DPMI, then
runs protected-mode client code while RetroOS mediates any required DOS/BIOS
excursions.

---

**Q:** Is DPMI supplied by real hardware, DOS, or RetroOS?

**A:**

DPMI is software. It is neither a CPU feature nor something plain MS-DOS
normally provides by itself.

```text
x86 CPU hardware
-> protected mode, 32-bit instructions, paging, descriptors, rings, traps, VM86

DPMI host software
-> standard API that exposes those facilities safely to a DOS extender

DOS extender/game
-> uses the DPMI API to run protected-mode DOS code
```

Historically, a DPMI host could be bundled with an extender such as DOS/4GW,
supplied as a separate program such as CWSDPMI, or supplied by Windows for DOS
applications. In RetroOS, RetroOS is the DPMI host. On bare metal it implements
the API using real x86 protected-mode mechanisms; in hosted execution it uses
the corresponding interpreter/KVM backend mechanisms.

---

**Q:** What are the GDT and LDT?

**A:**

The GDT (Global Descriptor Table) and LDT (Local Descriptor Table) are x86
tables that describe memory segments and their permissions. A segment descriptor
contains a base address, limit, type, privilege level, and 16-/32-bit mode
information. A selector in a register such as `CS`, `DS`, or `SS` chooses a
descriptor.

```text
CS selector -> code descriptor -> code location and execution rules
DS selector -> data descriptor -> data location and access rules
```

The GDT is system-wide. RetroOS uses it for its ring-0/ring-1/ring-3 segments,
the TSS, and other shared system descriptors.

The LDT is local to a protected-mode client. In RetroOS it is effectively
per DOS/DPMI thread. A DOS extender asks the DPMI host for selectors and
descriptors; RetroOS creates the corresponding LDT entries so the client can
use its own code, data, and stack segments without modifying the machine-wide
GDT.

Segmentation is mostly unimportant to ordinary modern 64-bit software, but it
is essential compatibility machinery for 16-/32-bit DOS extenders and DPMI.

---

**Q:** Is RetroOS's LDT actually a DOS extender's GDT?

**A:**

No. RetroOS's LDT is the DOS/DPMI client's local descriptor table, not a
client-owned GDT.

```text
RetroOS GDT
|- kernel and user descriptors
|- TSS descriptor
`- descriptor for the currently active DOS thread's LDT

DOS/DPMI thread's LDT
|- client code, data, and stack descriptors
|- DPMI-managed descriptors
`- RetroOS protected-mode stub descriptors
```

A DOS extender does not normally modify the machine-wide GDT. It requests a
selector through DPMI; RetroOS allocates/configures an LDT entry and returns
the corresponding selector. The CPU's `LDTR` register identifies the active
LDT through an LDT descriptor stored in the GDT, and RetroOS changes the active
LDT when it switches to a DOS/DPMI thread.

---

**Q:** What are the TSS and IDT? Are these traps handled by the x86 processor, software, or both?

**A:**

They are both x86 processor features configured by the operating system. The
CPU performs protected control transfer; RetroOS supplies the tables and the
handler code that decides what an event means.

### IDT: Interrupt Descriptor Table

The IDT is an array of up to 256 entries. Each entry maps an event number (a
vector) to a handler address and privilege rules. Examples include vector 13
for a general-protection fault, vector 14 for a page fault, vectors 32 and 33
for timer and keyboard interrupts, and software interrupt vectors such as
`0x21` or `0x80`.

```text
CPU detects an event
-> looks up its vector in the IDT
-> saves return state
-> enters the configured handler
-> handler decides what to do
-> IRET can resume the prior code
```

### TSS: Task State Segment

The TSS is another x86-defined structure. Although old x86 software could use
it for hardware task switching, modern kernels primarily use it for protected
execution context. In RetroOS, its relevant roles are:

1. Providing protected-stack information when an event transfers control from
   ring 3 to a more privileged handler.
2. Holding the I/O Permission Bitmap (IOPB), a bitset that says which I/O
   ports a less-privileged task may access.

```text
bitmap allows a port -> guest IN/OUT can execute directly
bitmap denies a port  -> CPU raises #GP, so RetroOS can emulate or reject it
```

RetroOS rebuilds this bitmap when it switches DOS tasks, using the
personality, machine configuration, and console focus.

### Hardware and software responsibilities

| Work | Performed by |
| --- | --- |
| Detecting a protected `IN`/`OUT`, page fault, or CPU exception | x86 CPU hardware |
| Receiving a timer or keyboard interrupt | Hardware interrupt controller and x86 CPU |
| Looking up the handler in the IDT | x86 CPU hardware |
| Switching to a protected stack and saving return state | x86 CPU hardware, using OS configuration |
| Decoding the cause, DOS ABI behavior, device emulation, scheduling | RetroOS software |
| Installing the IDT/TSS and choosing I/O permissions | RetroOS software |
| Returning with `IRET` | Software issues the instruction; the CPU performs the return |

For a blocked port access such as `OUT 0x60`, the CPU checks the I/O bitmap,
raises #GP, and enters RetroOS's IDT handler. RetroOS decodes the instruction,
updates its virtual device state, and resumes the DOS program. For `INT 21h`,
the DOS program intentionally asks for an IDT-based transfer, but the DOS
service implementation behind it is RetroOS software.

An analogy: the IDT and TSS are CPU-supported routing and access-control
machinery; RetroOS fills in the route map and performs the actual service.

### Source pointers

- [Descriptor and TSS/IOPB setup](https://github.com/nistvan86/RetroOS/blob/master/arch-metal/src/descriptors.rs)
- [Trap handler](https://github.com/nistvan86/RetroOS/blob/master/arch-metal/src/traps.rs)
- [I/O policy](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/io_policy.rs)

---

**Q:** Is CONFIG.SYS supported?

**A:**

Yes, but not as a full traditional DOS `CONFIG.SYS` implementation. RetroOS
treats `C:\CONFIG.SYS` as a small boot configuration and DOS-environment file:

```text
KEY=VALUE
# comment
; comment
```

It reads this before the first DOS program starts, converts the entries into the
master DOS environment, and passes that environment to DN, `COMMAND.COM`, and
launched DOS programs. The supplied configuration uses values such as:

```text
COMSPEC=C:\BOOT\COMMAND.COM
PATH=C:\;C:\BOOT;C:\TC;C:\BORLANDC\BIN
SB_AUDIO=native
ADLIB=A388
BLASTER=A220 I7 D1 H5 P330 T6
ULTRASND=240,3,3,5,5
ULTRADIR=C:\ULTRASND
```

These set command lookup, sound policy, and the Sound Blaster/AdLib/GUS/MIDI
configuration visible to DOS software. A root `C:\CONFIG.SYS` takes precedence;
otherwise RetroOS uses its embedded `C:\BOOT\CONFIG.SYS` fallback.

Traditional kernel directives such as `DEVICE=`, `DEVICEHIGH=`, `FILES=`,
`BUFFERS=`, `DOS=HIGH,UMB`, and `SHELL=` are not implemented as DOS directives.
RetroOS does not have a conventional `CONFIG.SYS` device-driver loading phase.

### Source pointers

- [CONFIG.SYS loading](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/startup.rs)
- [CONFIG parser](https://github.com/nistvan86/RetroOS/blob/master/kernel/src/kernel/dos/dos.rs)
- [Supplied configuration](https://github.com/nistvan86/RetroOS/blob/master/etc/CONFIG.SYS)

---

**Q:** Does that mean traditional drivers such as MSCDEX are unsupported?

**A:**

Yes. Traditional CD-ROM support normally used a low-level DOS driver in
`CONFIG.SYS`, followed by the MSCDEX extension in `AUTOEXEC.BAT`:

```text
CONFIG.SYS: DEVICE=OAKCDROM.SYS /D:MSCD001
AUTOEXEC.BAT: MSCDEX /D:MSCD001
```

RetroOS does not load `DEVICE=` drivers and does not currently provide the
MSCDEX API, CD-ROM device stack, or CD filesystem support that such a setup
expects. A DOS program can read ordinary files on RetroOS-supported storage and
filesystems, but software that requires a DOS CD-ROM drive needs a dedicated
compatibility implementation or an alternative data path.

---

**Q:** Are there plans to support an actual MS-DOS or FreeDOS distribution?

**A:**

No such plan is stated in the current roadmap or design notes. RetroOS describes
its own DOS/DPMI personality as the DOS-compatible execution environment and
boots its own DN, `COMMAND.COM`, and fallback `CONFIG.SYS`.

There are references to FreeDOS as a behavioral comparison and to external DPMI
tooling, but they do not describe booting the FreeDOS or MS-DOS kernel. The
current direction is to increase compatibility with DOS applications, not to
run an actual DOS distribution as a guest kernel.

---

**Q:** Does this mean complex software such as Windows 95 cannot run? In theory, how could it be supported? Would that need a DOS personality with fewer abstractions?

**A:**

Windows 95 is not currently supported, and it is much more than a complex DOS
application. After its DOS-like bootstrap phase, it runs its own kernel and
virtual-device drivers (VxDs), expecting to control protected-mode memory,
interrupts, timers, and device drivers. That conflicts with RetroOS's ownership
of those resources.

It would not be solved by making the DOS personality less abstract. Two
theoretical paths are possible:

1. **Run actual Windows 95 in a full virtual machine.** RetroOS would expose a
   virtual CPU privilege environment and a complete enough virtual PC—BIOS,
   PIC, PIT, DMA, VGA, storage, keyboard, and related hardware—so Windows
   believes it owns the machine while RetroOS mediates it.

2. **Create a Windows compatibility personality.** RetroOS would implement or
   translate enough Win16/Win32 API and ABI behavior for selected applications,
   without booting the real Windows 95 kernel.

The roadmap contains only the earliest planning item: define a Windows
compatibility strategy above the shared compatibility core. The design says the
CPU and memory execution primitives should remain generic while Windows ABI/API
translation belongs in compatibility code.

---

**Q:** Is the proposed Windows direction analogous to supporting a Windows x86 ABI with Wine, where the implementation calls are virtualized?

**A:**

Yes, for a Windows compatibility personality, Wine is the useful broad analogy.
More precisely, it would be API/ABI translation rather than hardware
virtualization:

```text
Windows application
-> Windows ABI/API personality
-> RetroOS process, memory, VFS, graphics, input, and sound services
-> RetroOS kernel and arch backend
```

The application's x86 instructions could run natively on x86 metal or through
the interpreter backend. Its Windows-facing behavior—PE loading, Win16/Win32
APIs, handles, processes, files, and similar services—would be implemented or
translated by RetroOS.

This differs from booting Windows 95 itself, which would require a whole-system
virtual machine for the Windows kernel and VxDs. In the compatibility-personality
case, RetroOS would aim to run applications without running the Windows kernel.

### Source pointers

- [Windows compatibility roadmap item](https://github.com/nistvan86/RetroOS/blob/master/ROADMAP.md)
- [Compatibility-layer design direction](https://github.com/nistvan86/RetroOS/blob/master/DESIGN.md)
- [Long-term personality model](https://github.com/nistvan86/RetroOS/blob/master/OUTLOOK.md)

---

**Q:** Are USB devices such as keyboards, mice, and storage supported? Which USB profiles are supported?

**A:**

USB support is currently narrow. The implemented physical-device path is an
xHCI host controller with a USB HID keyboard. The driver enumerates root-hub
ports, identifies a HID keyboard interface, receives interrupt-IN reports,
and translates HID usages into the same key/scancode queue used by the legacy
i8042 keyboard path. This has been verified on real full-speed USB hardware.

An HID mouse interface is recognized while descriptors are being classified,
but it is not armed or connected to the input path. DOS mouse/INT 33h support
exists separately, but host mouse-event injection remains incomplete. USB mass
storage, USB CD-ROM, hubs, audio, networking, serial, Bluetooth, MTP, and
other USB classes do not have end-to-end implementations. Storage probing is
currently ATA and NVMe only; USB Mass Storage is mentioned only as a possible
future block backend.

---

**Q:** Is xHCI USB 3.0? Are older USB chipsets unsupported?

**A:**

xHCI is the host-controller interface introduced for USB 3.x. An xHCI
controller can also manage USB 2.0 and USB 1.x devices, so an ordinary USB 2
keyboard can work when its port is routed through xHCI.

RetroOS implements xHCI only. It has no drivers for the older UHCI and OHCI
(USB 1.1) or EHCI (USB 2.0) controller families. Therefore a machine whose USB
ports are controlled only by one of those older controllers cannot use the
current USB keyboard path.

---

**Q:** Does the kernel support hot-plugging devices after boot?

**A:**

No general hot-plug framework exists today. PCI discovery and storage probing
happen during startup. Disks are retained for the boot lifetime; there is no
rescan, removal notification, or disconnect/unmount path.

The xHCI driver enumerates connected root-hub ports once during initialization
and chooses one keyboard. Although xHCI hardware can report port-status
changes, the ongoing poll loop processes keyboard transfer events only. Plugging
or unplugging a USB keyboard after boot does not cause re-enumeration or
recovery.

---

**Q:** Is networking supported?

**A:**

Networking is available only in the hosted/interpreter build, primarily for
the Linux personality. Linux socket calls are proxied directly to the host
operating system's `std::net`; RetroOS is not itself providing a NIC driver,
Ethernet framing, IP stack, DHCP, or routing in this configuration.

The hosted implementation is limited to IPv4 and TCP streams/listeners
(`connect`, `bind`, `listen`, `accept`, `send`, `recv`, and related calls).
UDP, IPv6, raw sockets, and a complete non-blocking event model are absent.
On bare metal there is currently no NIC driver or TCP/IP stack, so Linux socket
calls fail with `ENOSYS`. The intended future shape is a NIC driver plus a
network stack behind the same socket-backend interface. There is also no DOS
packet driver, NE2000, IPX, NetBIOS, or Winsock-style implementation.

---

**Q:** Is it a goal for RetroOS to support non-x86 hosts or foreign guest architectures, such as a C64?

**A:**

It is an explicit long-term direction, but not a current capability. The
project's outlook separates the host execution substrate (native or
interpreted), the guest ISA, and the OS personality. Its ambition is that a
guest runs natively when host and guest ISA match, and is interpreted otherwise.

Today both metal and interpreter backends are x86-centric. The concrete
roadmap names an interpreted ARM backend and then native ARM metal support;
it does not yet implement them. A C64 is not mentioned as a planned target.
Supporting it would require more than a generic ABI adapter: a 6502/6510
interpreter plus a C64 machine model, including the ROM conventions, VIC-II,
SID, CIA chips, keyboard/joystick I/O, and storage/tape behavior. That would
be a dedicated C64 compatibility personality or whole-machine emulator built
on the wider framework.

---

**Q:** Why does RetroOS implement a Linux ABI as well as DOS? Is Linux mainly for preloaders, frontends, or configuration utilities?

**A:**

The repository does not state one single reason for choosing Linux, but the
implementation shows that it is a second practical compatibility personality,
not a preloader. RetroOS boots and loads its own configuration through the
DOS-oriented DN/`COMMAND.COM` path; Linux is not needed to boot or configure
the system.

ELF binaries use the Linux personality while `.COM` and MZ `.EXE` programs use
the DOS personality. This lets RetroOS run static or musl-linked Linux user
programs such as BusyBox and a Unix-like shell, with files, processes, pipes,
memory mapping, polling, and selected sockets. It is still a partial Linux ABI,
not a full Linux distribution. Linux also serves as a useful architectural
testbed: the cross-ISA roadmap specifically proposes an AArch64 Linux ABI shell
over shared syscall semantics.

---

**Q:** Is Linux intended as a shortcut for supplying missing DOS commands and making the DOS environment more complete?

**A:**

No such goal or fallback mechanism is present. RetroOS's own `COMMAND.COM`
implements DOS-oriented built-ins, DOS `PATH` search, `.COM`/`.EXE`/`.BAT`
rules, batch behavior, and compatibility launchers. Keeping it small is also
deliberate because its conventional-memory footprint affects DOS games.

Linux/BusyBox commands would not transparently substitute for DOS commands:
they use Unix paths, environment conventions, argument rules, shell syntax,
and filesystem expectations, and they cannot implement the DOS `INT 21h` API
that DOS applications call. The supplied Linux shell explicitly discards the
inherited DOS environment and creates a clean Unix-like environment because
the two are incompatible.

RetroOS can detect an ELF during a generic fork/exec request and create a
separate Linux-personality child, including when the launch originated on the
DOS side. That is mixed-personality process launching, not delegation of DOS
shell commands to Linux.

---

**Q:** Is RetroOS essentially trying to do what DOSBox does, but closer to hardware and without a heavyweight host OS?

**A:**

That is a useful high-level analogy, especially for RetroOS's hosted DOS path.
Like DOSBox, RetroOS supplies a DOS/PC-compatible environment: DOS and BIOS
calls, DPMI, video, timers, input, sound, and selected port behavior.

The difference is that RetroOS is also a bootable operating system. On
bare-metal x86 it does not require Linux, Windows, or another host OS beneath
it. It may use real hardware where suitable and safe, while virtualizing the
old-PC behavior that DOS software expects. DOS is one personality of its shared
kernel rather than the whole project.

---

**Q:** How do DOSBox and the RetroOS DOS personality compare?

**A:**

DOSBox is currently the broader and more mature DOS compatibility environment.
It emulates a complete conventional DOS gaming PC within a host OS, with broad
input, media, peripheral, graphics, sound, and networking coverage. Its main
strength is compatibility with the large existing DOS-game ecosystem.

RetroOS has a narrower, application-driven DOS implementation. It has custom
DOS/BIOS/DPMI services, virtual PIC/PIT/DMA/keyboard/VGA/sound state, and
particular depth around protected-mode DOS extenders and selected games and
Borland tooling. Its hosted backend is DOSBox-shaped, but on x86 metal it can
run guest instructions natively and can selectively use real hardware.

RetroOS currently lacks several conventional DOSBox capabilities: floppy and
CD-ROM/MSCDEX support, USB storage, DOS networking, serial/parallel/printer
emulation, joystick support, and many sound-device variants. Its keyboard path
is more complete than its mouse path. Neither project is simply an MS-DOS
distribution.

---

**Q:** Can DOSBox run Windows 95?

**A:**

Original DOSBox is not a well-supported Windows 95 target; its focus is DOS
applications and games. DOSBox-X, however, is a DOSBox fork with a much broader
virtual-PC model and explicitly supports installing and booting Windows 95.

This illustrates the distinction between DOS application compatibility and
whole-system virtualization. Windows 95 needs to boot its own underlying DOS,
kernel, and VxDs against sufficiently complete virtual hardware. RetroOS does
not currently provide that environment.

---

**Q:** Is DOSBox-X architecturally completely different from DOSBox? How can it boot Windows 95?

**A:**

No. DOSBox-X is a fork of DOSBox and retains the same basic shape: a host
application emulating an x86 CPU and PC devices. It extends the emulated PC
from the subset needed by DOS games toward a configurable pre-2000 machine
suitable for booting DOS-based operating systems.

It does not implement Windows APIs. Instead, it presents a virtual CPU, BIOS,
memory, disks, CD-ROM, video, sound, input, and optional networking devices;
Windows 95 boots from its own disk image and loads its own kernel and drivers
against those virtual devices.

---

**Q:** How could a RetroOS implementation run real Windows 95 close to native speed?

**A:**

Booting real Windows 95 would be a hardware-virtualized guest environment,
not merely an ABI personality. On a modern x86 CPU with Intel VT-x or AMD-V,
Windows user code and much of its kernel could execute directly in guest mode.
RetroOS would regain control only for configured VM exits and virtual-device
operations. Nested paging (EPT/NPT) would keep memory virtualization efficient.

CPU-heavy workloads could approach native speed. Storage, graphics, sound,
networking, and compatibility with direct device access would determine much
of the remaining overhead. A compatibility personality that reimplements
Windows APIs for applications could also run application instructions natively,
but it would not boot the real Windows 95 kernel.

An Atom N270 lacks Intel VT-x, so it cannot use this hardware-assisted
whole-system approach. DOS VM86 applications can still run efficiently there,
but actual Windows 95 would need software virtualization or dynamic binary
translation and would be significantly slower.

---

**Q:** Where should RetroOS cut the networking abstraction, and what were DOS packet drivers?

**A:**

The recommended cut is the Ethernet-frame boundary. `arch-metal` should own
unsafe NIC details—PCI/MMIO or port access, DMA rings, cache/DMA discipline,
and IRQ acknowledgement—and expose a safe capability that transmits and
receives owned Ethernet frames. The kernel can then apply policy, queue frames,
and optionally run a TCP/IP stack. Linux sockets and DOS networking become
separate consumers above that common link layer.

A classic DOS packet driver was usually a small TSR that controlled one NIC but
exported a hardware-independent software-interrupt API, commonly `INT 60h`.
DOS TCP/IP stacks and applications registered for packet types, sent complete
Ethernet frames, and received matching frames through callbacks. RetroOS should
emulate that packet-driver API rather than load a guest's hardware-specific NIC
driver.

Hardware IRQ code must only enqueue frames. The kernel should later deliver
packet-driver callbacks through the DOS virtual interrupt/scheduling machinery,
not execute arbitrary DOS callbacks in a NIC interrupt handler.

---

**Q:** Could the PXE-provided UNDI raw-Ethernet logger be used for DOS `INT 60h` packet-driver support?

**A:**

Yes, it is a strong first backend, but it is not yet a complete packet driver.
The `work/pxe-undi-rlog` branch has proved that retained PXE UNDI firmware can
be started, initialized, opened, and used to transmit raw Ethernet frames on
the physical target. That is enough for the packet driver's transmit operation.

The branch has only restricted receive handling: it recognizes one private
control frame used for remote reboot. It does not yet queue arbitrary received
frames, filter and deliver them to clients, provide packet-driver callbacks, or
reliably recycle transmit buffers. It also depends on a usable PXE firmware
handoff, so it is a backend for PXE-booted firmware/platform combinations, not
a universal NIC solution.

A production refactor should move the protected-mode firmware bridge,
low-memory mappings, selector handling, and buffer lifetime management below
the `arch` boundary. The kernel should receive only safe copied frames.

---

**Q:** How close is retained PXE/UNDI initialization to initializing a NIC without PXE?

**A:**

For the UNDI lifecycle, the branch is already close: it performs `STARTUP`,
`INITIALIZE`, `GET_INFORMATION`, and `OPEN` rather than merely using a
pre-opened firmware channel.

But it still relies on a vendor NIC driver already loaded by the PXE option ROM,
its retained `!PXE` entry point, firmware descriptors, and legacy BIOS
services. A non-PXE boot might leave those structures usable, but that is a
firmware-specific experiment rather than a portable guarantee.

Writing a native driver is a much larger step. RetroOS would need PCI setup,
reset and link management, MAC/EEPROM access, DMA RX/TX descriptor rings,
interrupt or polling logic, buffer ownership, completion reclamation, and
recovery. Retained UNDI is therefore valuable for initial bring-up, but native
drivers are needed for firmware-independent networking.

---

**Q:** Can RetroOS compile Linux NIC drivers to obtain broad hardware support?

**A:**

Not directly. A Linux NIC module depends on a large Linux-kernel environment:
PCI and DMA APIs, interrupts/NAPI, timers and work queues, allocators and
locks, `sk_buff` packet buffers, PHY helpers, and network-device registration.
RetroOS does not provide this environment, so Linux modules cannot simply be
loaded or compiled unchanged.

The viable reuse method is a device-driver environment (DDE): compile selected
Linux driver source with a driver-specific Linux-API shim that maps it to
RetroOS's PCI, DMA, IRQ, and memory primitives, then expose only a safe
Ethernet-frame capability to the kernel. This is a proven approach, but it is
still a porting project, not free driver support. Generic mini-Linux shims tend
to become difficult to maintain; tailored support for a chosen driver family
is more realistic.

The practical strategy is to use UNDI as an immediate firmware backend, use
vendor manuals and Linux source as references for small native drivers, use a
Rust network stack such as smoltcp above the frame boundary, and reserve a
tailored DDE port for hardware whose driver complexity makes a native driver
unreasonable. Importing Linux driver code also requires a deliberate GPL-2.0
licensing review; the Linux syscall exception does not generally cover driver
reuse.

---

**Q:** Could RetroOS instead be embedded in Linux as a privileged kernel module, so that it can execute DOS code with low-level hardware access?

**A:**

Not as the existing bare-metal `arch-metal` backend. A Linux module is already
ring 0 code, but Linux owns the IDT, GDT/TSS, page tables, scheduler, interrupt
controllers, PCI resource allocation, DMA/IOMMU policy, and device drivers.
`arch-metal` cannot independently take over those global facilities while Linux
continues to run.

The existing hosted `arch-interp` path is the appropriate relationship: Linux
remains the hardware owner and RetroOS runs as a hosted process, using either
interpretation or KVM where available. A small Linux helper driver could expose
one deliberately claimed device to a hosted RetroOS process, but that is not
the same as embedding the bare-metal kernel. An Atom N270 lacks VT-x, so this
hosted arrangement would use interpretation/dynamic translation rather than
KVM acceleration.

---

**Q:** What would it mean to drive the RetroOS event loop from a dedicated Linux kernel thread?

**A:**

It would be a new Linux-hosted architecture adapter, not a new build of
`arch-metal`. Linux would schedule a dedicated `kthread` that owns one RetroOS
instance. RetroOS's own DOS/Linux threads remain virtual scheduler objects;
they do not become Linux kernel threads one-for-one.

Conceptually the adapter's loop would drain Linux device events into RetroOS
queues, run one bounded RetroOS scheduling slice, then yield as necessary to
Linux. Linux IRQ callbacks would only enqueue events and wake the worker; they
must not execute DOS callbacks or the RetroOS scheduler directly in interrupt
context.

The adapter would translate Linux-owned resources into RetroOS abstractions:
host memory or KVM memory slots into guest RAM, Linux input events into virtual
keyboard/mouse events, Linux block/network/audio services into virtual devices,
and Linux timers/wakeups into RetroOS timer events. Direct port I/O and control
of global x86 state cannot be passed through. A normal hosted process using the
public KVM API is generally cleaner and safer than doing this in a Linux kernel
module.

---

**Q:** Can RetroOS use Linux's device ecosystem without becoming a KVM guest under Linux?

**A:**

Yes. The most practical method is a selective device-driver environment (DDE).
RetroOS would keep ownership of the machine and provide a small compatibility
layer to one imported driver family. The imported source would be rebuilt into
RetroOS, not loaded as a Linux `.ko` module.

The compatibility layer supplies only the Linux-style services the chosen
driver actually needs: allocation, locks, timers/work queues, PCI discovery,
DMA, interrupts, and packet buffers. Above it, RetroOS exposes its own stable
interfaces such as Ethernet frames, block requests, or HID events. Genode's
tailored DDE designs are a concrete precedent for this approach.

Other forms of reuse are to use Linux source and hardware quirks as a reference
for small native drivers, or to use a smaller pre-OS driver corpus such as
iPXE for wired NICs. A more ambitious alternative is for a RetroOS-owned
hypervisor to run a small Linux driver appliance VM; RetroOS remains the host
in that design, but it needs hardware virtualization and preferably an IOMMU,
so it is not suitable for the Atom N270 class.

---

**Q:** How is iPXE different from PXE?

**A:**

PXE is a firmware-defined network boot interface. A vendor PXE option ROM
usually provides DHCP/TFTP boot services plus UNDI, a minimal NIC interface.
iPXE is an open-source boot firmware implementation that can replace,
chainload from, or extend such vendor PXE firmware. It includes native NIC
drivers and adds protocols and features such as HTTP(S), iSCSI, and scripting.

For RetroOS, retained vendor UNDI is a convenient but firmware-dependent
raw-Ethernet backend. iPXE is interesting because its source contains native
NIC drivers. Booting through iPXE does not itself leave a general-purpose
network service available after RetroOS starts; using those drivers at runtime
requires porting their support environment into RetroOS.

---

**Q:** Where does iPXE live, and how does a BIOS know to boot it?

**A:**

The BIOS does not inherently know iPXE. It starts an ordinary configured boot
target, which then launches iPXE. iPXE may live in a NIC option ROM, in
motherboard firmware, on a bootable floppy/disk/CD/USB image, or as a program
chainloaded by a vendor PXE ROM or another bootloader.

For example, a legacy PC can boot `BIOS -> disk boot sector -> iPXE -> NIC
driver -> DHCP -> RetroOS`. Once RetroOS has taken control, iPXE normally no
longer runs. Treating it as a continuing NIC backend requires a deliberate
port, not merely booting through it.

---

**Q:** Who provides iPXE for a particular motherboard? Is it publicly available to an OS after boot?

**A:**

iPXE is maintained as a public open-source project. Its drivers are selected
for the installed network controller, not for a motherboard model. Users can
use a prebuilt image or build an image that includes the relevant driver.

It is normally a pre-OS environment, not a resident operating-system service.
After boot, RetroOS cannot simply call a previously executed iPXE image. It
must either use retained vendor PXE/UNDI firmware or compile/adapt selected
iPXE driver code into its own kernel.

---

**Q:** Does iPXE only support recent hardware? Could it boot RetroOS on a Pentium I with a legacy NIC?

**A:**

No. iPXE supports legacy PC BIOS builds and contains drivers for many old PCI,
ISA, EISA, and MCA-era Ethernet adapters, including NE1000/NE2000 clones,
3Com 3c509/3c515 cards, Intel EtherExpress Pro/10, and several WD/SMC cards.

A Pentium I can therefore boot RetroOS through an iPXE floppy, CD, disk, or
option ROM if the precise NIC is supported. The practical constraints are the
NIC's exact controller, the available boot medium, and any option-ROM size
limit; UEFI, 64-bit mode, and hardware virtualization are not required.

---

**Q:** Has iPXE been used as an OS network-driver basis rather than only for booting?

**A:**

Yes. Genode has a `dde_ipxe` device-driver environment for executing iPXE
network drivers behind its own OS-facing NIC interface. It uses iPXE as a
source of low-level driver code while the OS owns the packet queues and network
services.

The analogous RetroOS arrangement would put DOS `INT 60h` packet-driver
services, Linux-personality sockets, and kernel networking above a shared
Ethernet-frame interface, with an iPXE-derived native driver below it. Firmware
UNDI and a native iPXE driver should be alternative backends, not concurrent
owners of the same NIC.

---

**Q:** On the D945GSEJT, can RetroOS PXE-boot normally and then bring up an embedded iPXE-derived driver?

**A:**

Yes; use a clean ownership hand-off. Firmware PXE/UNDI first performs DHCP and
loads RetroOS into RAM. The early kernel then stops relying on UNDI, disables
the old NIC state as needed, resets the controller, allocates its own DMA rings
and buffers, and lets the native driver own the NIC from then on. It can retain
or reacquire network configuration, normally by running DHCP again.

The D945GSEJT has a Realtek 8111D Gigabit controller. The exact PCI ID should
be checked on the target before selecting the corresponding iPXE Realtek driver
family. A first implementation can poll from the RetroOS event loop; IRQ-based
receive can follow after reset, receive, transmit-completion, and recovery
paths are reliable.

---

**Q:** What would a `dde_ipxe`-style layer in RetroOS contain? Does iPXE dynamically load drivers?

**A:**

iPXE normally does not dynamically load NIC drivers from a filesystem. Driver
source is compiled and selected code is statically linked into its final ROM,
disk, or EFI image. At runtime it probes hardware, such as PCI IDs, and chooses
from drivers already built into that image.

RetroOS should use the same built-in model at first: compile selected iPXE C
sources into the kernel and offer them a small C ABI for PCI/MMIO access,
DMA-safe buffers, timeouts, logging, and polling or interrupt notification.
Above the boundary, a Rust `LinkDevice`-style API owns Ethernet frames and
queues. The DOS filesystem and Linux-personality filesystem are not involved:
the driver is part of the kernel image.

Only the selected iPXE NIC driver and the support it truly needs should be
ported. DHCP/TFTP/HTTP, scripting, boot menus, and the iPXE shell are bootloader
features and should initially remain out of the runtime driver layer.

---

**Q:** Does RetroOS already have an unsafe C/FFI island like the proposed iPXE layer?

**A:**

Yes. The writable ext4 implementation imports the C library `lwext4`. Bazel
compiles it as freestanding i686 C for metal and links one relocatable object
into the kernel. Rust provides the C runtime functions it needs, including
`malloc`, `free`, string functions, and `qsort`, in `arch-metal`.

The integration intentionally has three layers: raw `repr(C)` and `extern "C"`
bindings, a safe Rust wrapper for ordinary filesystem operations, and a small
kernel-local bridge for block-device callbacks that cannot be made wholly safe.
An iPXE integration should follow this pattern, although NIC buffer ownership
and asynchronous receive/transmit events make its callback boundary more
complex than the filesystem one.

---

**Q:** Is `ipxe-sys` an existing component?

**A:**

No. `ipxe-sys` was a proposed RetroOS crate name, analogous to the existing
`lwext4-sys` crate. It would contain only raw Rust declarations for a deliberately
small RetroOS-owned C wrapper API: for example `probe`, `open`, `poll`,
`transmit`, and `close`.

It should not expose all iPXE internals to Rust. A narrow wrapper keeps the FFI
surface auditable and makes upstream driver updates manageable. A companion
safe Rust layer could then expose a normal RetroOS Ethernet-device interface.

---

**Q:** Is there an iPXE-like reusable driver layer for USB support?

**A:**

There are reusable USB host stacks, but USB has an additional layer of
complexity. A network driver ends at Ethernet frames. USB needs a host
controller driver (UHCI/OHCI/EHCI/xHCI), a USB core that manages ports, hubs,
enumeration, addresses, and descriptors, and class drivers for HID, storage,
serial, audio, Ethernet, and so on.

TinyUSB is a compact cross-platform C host/device stack with HID, mass-storage,
CDC serial, USB-serial-chip, MIDI, and hub support on its host side. U-Boot has
a bootloader-oriented USB subsystem. A tailored Linux USB DDE offers much
broader support and Genode is a precedent for porting Linux USB host-controller
and class-driver code behind OS-specific input and block interfaces.

---

**Q:** What exactly does TinyUSB support, and is it suitable for the D945GSEJT?

**A:**

TinyUSB host support currently includes HID keyboards/mice/generic HID, mass
storage, CDC-ACM, several common USB-serial chips, MIDI, and multi-level hubs.
It does not list host-side USB Ethernet classes, audio, printers, webcams,
Bluetooth, or UAS storage. Its device-side ECM/NCM/RNDIS support is the reverse
direction: making an embedded system appear as a USB network device to a host.

TinyUSB has a host-controller abstraction, but its supplied host-controller
drivers target specific embedded MCU families. It does not supply generic PCI
UHCI, generic PCI EHCI, or xHCI support for PC chipsets.

The D945GSEJT's ICH7-M provides UHCI and EHCI USB 2.0 controllers, not xHCI.
Consequently TinyUSB is not a drop-in solution for its onboard USB ports.
Using it would still require RetroOS to implement Intel PCI UHCI support for
low/full-speed devices and Intel PCI EHCI support for high-speed devices. It
could then potentially contribute the USB core, hub logic, HID, and basic mass
storage classes. For this particular PC board, a tailored Linux USB DDE is
closer to immediate broad hardware support; TinyUSB is more attractive on an
embedded target whose controller it already supports.

---

**Q:** Given that RetroOS is just about to begin the Linux DDE path, how should it be split into incremental stages? Is device discovery the good first step?

**A:**

Split device discovery into smaller stages. It is an excellent early hardware
milestone, but making Linux's own PCI subsystem discover devices and bind a
driver is already a relatively large integration effort. It brings in Linux
`pci_dev` objects, driver registration, initcalls, resource management, and
part of Linux's device model.

The first goal should instead be: can a small freestanding C component be
linked into the metal build, call a narrow RetroOS platform API, and inspect
PCI configuration space? That validates the C/Rust ABI, toolchain and linker,
logging, basic memory assumptions, and PCI access before Linux code is
introduced.

Suggested stages are:

1. Link and call a trivial freestanding C source file at boot, with no Linux
   headers or runtime. This proves the basic C island.
2. Provide narrow C callbacks for logging, ticks, allocation, and a read-only
   `pci_cfg_read32` operation; have C identify known D945 PCI functions.
3. Implement a RetroOS-owned typed PCI inventory: BDF, vendor/device IDs,
   class and programming interface, BARs, capabilities, and interrupt routing
   information. Test it independently of any DDE code.
4. Expose that inventory to C through a small, read-only adapter. Initially do
   not allow bus mastering, BAR mapping, reset, DMA, or IRQ registration.
5. Add the DDE runtime essentials: allocation, locks, deferred work, timers,
   and a cooperative entry point driven by the RetroOS event loop.
6. Let RetroOS claim a chosen PCI function, map a BAR, read harmless controller
   registers, and allocate a DMA-safe buffer.
7. Deliver an IRQ only as a RetroOS event; process it later in the DDE worker,
   never by running imported driver code directly in an interrupt handler.
8. Import the first carefully selected Linux slice. For USB, the useful proof
   is selected EHCI code plus minimal `usbcore` creating a root hub and
   reporting its ports.
9. Put a RetroOS-owned USB-host interface above that layer, then add useful
   class support such as a block device for mass storage and input events for
   HID.

The existing PCI helpers, physical-memory/DMA operations, and INTx event
handling provide useful starting points, but they should become a deliberate
capability boundary rather than being exposed as unrestricted port or physical
memory access to C.

For the D945GSEJT, an especially good first hardware proof is to enumerate its
ICH7 USB controller functions. The next proof is to have RetroOS claim and map
the EHCI controller's BAR and read its capability registers in polling mode.
That proves discovery, resources, and C integration without yet taking on IRQs
or USB transfers.

---

**Q:** With Ethernet in mind, are the stages through IRQ delivery shared with USB?

**A:**

Yes. The first seven stages should form one generic DDE platform, not a
USB-specific foundation. Both USB host controllers and Ethernet NICs need the
same core capabilities: PCI inventory and configuration access, validated
device claiming, BAR mapping, DMA buffers and descriptor rings, time, deferred
work, and IRQ-to-event delivery.

After that common boundary, the paths diverge:

```text
Shared DDE platform
 ├─ USB: EHCI/UHCI HCD -> usbcore -> RetroOS UsbHost -> storage/HID
 └─ Ethernet: NIC driver -> RetroOS LinkDevice -> Ethernet/IP/DOS packet API
```

Ethernet is a good early consumer of the common platform layer. A NIC driver
needs PCI, MMIO or I/O BARs, DMA, and interrupts, but does not require USB's
hub, enumeration, and class-driver layers. Once the shared capability boundary
is mature, a Linux `r8169`-style driver can ideally prove raw-frame transmit
and receive, and the USB EHCI/UHCI work can reuse the same foundation.

Ethernet need not be a prerequisite for USB. The key design decision is to use
generic names and interfaces such as PCI function, DMA allocation, and deferred
hardware event, rather than `usb_*` interfaces, through the common stages.

---

**Q:** Because RetroOS emulates DOS calls through software interrupts, does it run an actual DOS distribution such as MS-DOS or FreeDOS?

**A:**

No. The DOS personality is RetroOS's own compatibility implementation. It
provides selected DOS-visible conventions, interrupts, executable loading, and
services; it is not currently booting an unmodified MS-DOS or FreeDOS kernel
underneath the application.

That distinction explains both its strengths and limits. RetroOS can tailor a
small, protected compatibility environment around the applications it targets,
but compatibility depends on which DOS APIs, memory conventions, drivers, and
hardware assumptions it implements.

---

**Q:** What are COMMAND.COM and LOADFIX.CFG in a normal DOS installation and in RetroOS?

**A:**

In traditional DOS, `COMMAND.COM` is the command interpreter and part of the
resident DOS environment. It supplies the prompt, built-in commands, batch-file
execution, and program launching. RetroOS does not obtain those behaviours by
running a stock `COMMAND.COM`; its DOS personality supplies the parts it
chooses to emulate, and a separate RetroOS shell or launcher may provide the
user-facing command interface.

`LOADFIX` is traditionally a small DOS utility used to load a program above a
low-memory region, working around applications that misbehave when loaded too
low. A `loadfix.cfg` in RetroOS is therefore a compatibility-policy file: it
records which programs should receive a particular loading workaround. It is
not the normal system-wide configuration mechanism of a DOS distribution.

---

**Q:** Does lack of CONFIG.SYS and traditional DOS drivers mean MSCDEX and similar software are unsupported?

**A:**

Generally yes, unless RetroOS explicitly provides the relevant compatibility
surface. `CONFIG.SYS` commonly loads device drivers and configures DOS memory
managers. `MSCDEX` is an installable CD-ROM redirector that expects a matching
low-level CD driver and DOS driver chain.

RetroOS can instead expose files, disks, or CD images through its own virtual
DOS services, but it does not automatically gain compatibility with arbitrary
third-party DOS drivers. Those drivers often expect direct interrupts, I/O
ports, BIOS services, low-memory layouts, or DOS-kernel internals.

---

**Q:** Could RetroOS run Windows 95, and how would it achieve near-native speed? What about an Atom N270 without hardware virtualization?

**A:**

The current DOS personality is not sufficient for Windows 95. Windows 95
expects a much more complete DOS/BIOS startup environment, protected-mode
services, virtual-machine-manager behaviour, device drivers, and many
historical implementation details.

A plausible high-performance route is not full instruction emulation. On x86,
allow compatible user-mode and much protected-mode application code to execute
directly on the CPU, while virtualizing only privileged instructions, I/O,
interrupts, BIOS/DOS services, memory mapping, and device interfaces. That is
closer to a compatibility subsystem than to DOSBox's normal interpreter/dynamic
translator design.

Hardware virtualization can simplify privileged-guest execution, but an Atom
N270 cannot rely on it. Support there would need software techniques: carefully
controlled CPU modes, trap-and-emulate paths where available, binary patching
or interpretation for unsafe privileged paths, and strict limits on the guest
hardware model. It is possible in principle, but far larger than extending the
current DOS ABI.

---

**Q:** Is the desired direction analogous to Wine: implementing an x86/DOS or Windows ABI whose calls are virtualized?

**A:**

Yes, with an important qualification. Wine reimplements Windows-facing APIs on
top of a host operating system. RetroOS would reimplement selected legacy
machine-facing and DOS/Windows-facing contracts directly above its own kernel
and drivers. In both cases the application sees a familiar ABI while the
implementation beneath it is different.

The closer the target software is to relying on undocumented DOS, BIOS, or
hardware behaviour, the more RetroOS must emulate a machine rather than merely
translate a high-level API.

---

**Q:** What practical source could speed up NIC support, and are there quick wins from firmware-heavy Wi-Fi devices?

**A:**

For a general-purpose OS architecture, Linux drivers are the strongest source
of mature device knowledge, not because they can be compiled unchanged, but
because a scoped driver-domain environment can supply the Linux assumptions
they require. The viable strategy is a Linux DDE-style port: retain selected
driver code and provide a deliberately small compatibility layer for PCI, DMA,
interrupts, time, allocation, locks, and deferred work.

Firmware blobs do not usually create a universal host-side NIC API. They move
some protocol and radio work into a device, but the host still needs a
family-specific transport, descriptor format, register protocol, reset path,
and firmware-loading sequence. Ethernet families with stable, widely deployed
drivers are a better early batching opportunity than Wi-Fi; a single driver
such as `r8169` can cover a related Realtek family, but not arbitrary NICs.

---

**Q:** Is it realistic to embed RetroOS in Linux as a privileged kernel module so it can run DOS code with low-level hardware access?

**A:**

Not as a simple build target. Linux owns the CPU scheduler, memory management,
interrupts, PCI resource assignment, IOMMU policy, and device drivers. A Linux
module cannot safely let RetroOS independently program hardware that Linux may
also own, nor can it freely establish the protected-mode and interrupt state a
standalone kernel expects.

An adapter could run a RetroOS event loop from a dedicated Linux kernel thread,
but that is a port. The adapter would translate Linux timers, wait queues,
interrupt notifications, allocation, and device access into RetroOS concepts.
DOS execution would need a constrained sandbox and Linux-mediated I/O rather
than the standalone kernel's direct hardware model. KVM is the usual clearer
boundary when a guest needs its own machine-like privilege model.

---

**Q:** Are there other ways to use Linux's driver and device ecosystem without turning RetroOS into a KVM guest?

**A:**

Yes: import selected Linux driver subsystems into a driver domain, as Genode's
Linux DDE work demonstrates. RetroOS would keep ownership of its kernel and
hardware policy, but supply the narrow Linux services required by a selected
driver. The imported driver exposes a RetroOS-native interface such as
`LinkDevice` or `UsbHost`; Linux types do not leak into the rest of the kernel.

This trades KVM's broad, ready-made virtual machine boundary for a narrower and
more difficult source-level compatibility boundary. It is best done one device
family at a time.

---

**Q:** Can normal PXE boot be retained while RetroOS later brings up embedded iPXE-derived networking on the D945GSEJT?

**A:**

Yes. Firmware PXE can remain solely the boot transport: firmware downloads and
starts RetroOS, then RetroOS uses the temporary PXE UNDI path only as long as
needed for early diagnostics. A linked-in iPXE-derived driver or later Linux
DDE NIC driver can then claim and initialize the NIC under RetroOS control.

The handover must be explicit. RetroOS should stop using UNDI, quiesce or reset
the device, take ownership of its PCI/DMA/IRQ resources, and bring it up through
the runtime driver. It must not have both firmware UNDI and the runtime driver
programming the same NIC concurrently.

---

**Q:** Could FreeDOS USB support be reused for RetroOS?

**A:**

FreeDOS USB projects are useful as references for DOS-facing conventions and
for understanding how legacy USB stacks expose keyboard, mouse, and storage
services. They do not remove the hard lower layer: RetroOS still needs host
controller support for the actual UHCI/EHCI/xHCI hardware, DMA, timing, and
interrupts.

They are therefore less attractive than a Linux DDE host-controller route for
the generic RetroOS kernel. They may later help provide a DOS-visible interface
above a RetroOS-native USB service.

---

**Q:** If the initial goal is generic USB keyboard, mouse, and storage support with minimal self-written code, what is the best route?

**A:**

Use a scoped Linux USB DDE for the host-controller and USB-core layers, then
define RetroOS-owned interfaces above it. On the D945GSEJT, begin with Linux
EHCI for high-speed devices and add UHCI for the common low/full-speed keyboard
and mouse case. The existing native xHCI code cannot drive that board's ICH7
USB controllers.

Keep the imported boundary as low as practical: host-controller driver plus
USB core, hubs, enumeration, and transfer scheduling. For the first useful
storage result, a small native USB bulk-only-transport/SCSI adapter can expose
a RetroOS `BlockDevice`, which then feeds the existing volume/filesystem path.
HID can similarly be translated into RetroOS input events. This avoids pulling
in the much larger Linux SCSI, block, input, and filesystem stacks.

---

**Q:** What does Genode's Linux USB integration show about the actual integration surface?

**A:**

Genode is a useful source map, not a library to link directly. Its Linux port
definition fetches a pinned Linux source tree, while its PC USB-host component
builds a selected collection of Linux USB core, hub, host-controller, and
kernel-support source files. The component supplies an `lx_emul` layer for
Linux primitives and drives that code from Genode's scheduler and device
services.

The integration surface is substantial: allocation, slab-like memory services,
timers, workqueues, locks, PCI configuration and resources, DMA mappings,
interrupt handling, logging, and Linux initialization conventions. Genode
keeps Linux-derived USB host code within a dedicated component and translates
the result to native services. It also demonstrates that a native USB
bulk-storage adapter above the imported host stack can be smaller than
importing Linux's entire storage stack.

`lx_emul` itself is not directly reusable in RetroOS: its public interfaces are
deeply coupled to Genode's C++ environment, capability/session model, and
scheduler. RetroOS should use it as a checklist and source-selection precedent,
then implement its own small `retro_lx_emul` boundary.

---

**Q:** What is the concrete call path for a USB storage device on the D945GSEJT through a Linux DDE?

**A:**

For a high-speed USB stick, the intended path is:

```text
USB stick
  -> ICH7 EHCI controller
  -> Linux EHCI HCD in the DDE
  -> Linux usbcore and hub/enumeration logic
  -> RetroOS UsbHost transfer interface
  -> native USB bulk-only transport plus SCSI commands
  -> RetroOS BlockDevice
  -> Volume and existing filesystem layer
```

For a low/full-speed keyboard or mouse, the same upper USB core is used but
the ICH7 UHCI controller is needed beneath it. The DDE must establish the PCI
function, map its BAR, provide DMA buffers and IRQ events, and run Linux
deferred work outside the hardware interrupt context. The native boundary
should expose USB transfers and device information, not Linux `usb_device` or
SCSI types.

---

**Q:** Once a Linux DDE foundation exists for USB, should RetroOS still pursue iPXE for Ethernet?

**A:**

The current PXE UNDI logger is a board-specific bootstrap and is still useful
for early network diagnostics and boot. But if RetroOS has already built the
generic PCI/DMA/IRQ/workqueue boundary required for Linux USB DDE, the most
direct path to broad runtime Ethernet support is normally a selected Linux NIC
driver, such as the applicable Realtek-family driver for the D945GSEJT.

iPXE still has a niche: a small, boot-oriented runtime layer and potentially
older hardware with drivers iPXE supports. It should not be the immediate
priority merely to avoid Linux code. Maintaining two independent runtime driver
integration strategies before either is mature would multiply the work. Build
the generic DDE platform first, use the existing PXE branch for bootstrap
logging, and revisit a minimal iPXE tier only if it provides a concrete legacy
coverage advantage.

---

**Q:** Once RetroOS can send and receive raw Ethernet frames, how should networking progress? Can it support DOS packet drivers, Linux-personality sockets, DHCP/DNS, and NFS?

**A:**

Raw Ethernet is the hardware milestone, not yet a usable network service. The
NIC driver should end at a generic RetroOS `LinkDevice`: frame transmit and
receive, MAC address, link state, filters, DMA queues, and IRQ-driven
completion. Put an RX/TX dispatcher immediately above it so independent
consumers can coexist:

```text
Linux DDE NIC driver
        -> RetroOS LinkDevice
        -> RX/TX dispatcher
           |- RetroOS IP stack -> Linux-personality sockets -> VFS mounts
           `- DOS packet-driver INT 60h -> DOS applications' own IP stacks
```

The DOS packet-driver API can be an early consumer. It lets DOS applications
bring their own ARP/IP/TCP/UDP/DHCP implementation, so RetroOS need not first
provide a complete IP stack. RetroOS translates packet-driver send and receive
callbacks to frame traffic while retaining ownership of NIC DMA buffers; receive
data must be copied or supplied through a tightly bounded lease.

For RetroOS-managed networking, begin with a static IPv4 configuration and
Ethernet, ARP, IPv4, ICMP, and UDP. That is sufficient for reproducible QEMU
tests and network diagnostics. Then add DHCPv4 and DNS, followed by TCP and a
native socket core. The Linux personality should adapt that core to Linux-style
file descriptors and syscalls such as `socket`, `connect`, `sendto`, `recvfrom`,
`poll`, and `select`; it should not expose the particular IP-stack
implementation to applications.

The Rust `smoltcp` project is a possible no-std stack candidate to evaluate. It
offers raw, ICMP, UDP, TCP, DHCPv4, and DNS socket features, but explicitly
does not aim to implement every widely deployed networking feature.

NFS is possible above the existing VFS, but is considerably later than basic
TCP. It requires RPC/XDR encoding, file handles, retries and reconnects,
directory operations, caching policy, and VFS integration. A deliberately
narrow first target could be a single read-only, unauthenticated mount with a
statically configured server and export. NFSv3 normally also needs portmapper
and mountd; NFSv4 removes the separate mount protocol but adds more stateful
client behaviour. A mounted remote tree should appear as an ordinary RetroOS
VFS mount and could later be assigned a DOS drive letter.

---

**Q:** Does this architecture allow tunneling legacy DOS networking over the Internet, as DOSBox does for IPX games?

**A:**

Yes. An IPX-over-UDP tunnel is a good early networking feature because it
requires UDP but not a complete TCP stack, DNS resolver, or NFS client.

```text
DOS game
  -> IPX API or IPX driver interface
  -> RetroOS virtual IPX interface
  -> encapsulate IPX packet in UDP
  -> Internet relay or peer
  -> UDP decapsulation
  -> remote virtual IPX interface
  -> remote DOS game
```

Raw Ethernet broadcasts should not be forwarded directly across the Internet.
Instead, a UDP relay replicates virtual IPX broadcasts to the members of a game
room and forwards unicast packets to the intended peer. A relay is usually more
reliable than direct UDP peer-to-peer traffic because home NATs often block
inbound connections.

There are two routes. The preferred narrow route is to implement the DOS-visible
IPX API and tunnel its virtual IPX packets directly. The more general route is
to offer the DOS packet-driver API and intercept Ethernet frames with IPX
EtherType `0x8137` for tunnel delivery. The first has a smaller compatibility
surface for classic games; the second also supports applications that bring
their own IPX stack.

For trusted private use, a VPN such as WireGuard can also place the participants
on a private network, avoiding the need to expose a RetroOS-specific public
relay. The tunneling layer belongs above `LinkDevice` and UDP/IP, never inside
the Linux DDE NIC driver.

---

**Q:** Can a RetroOS IPX tunnel interoperate with DOSBox?

**A:**

Yes, if RetroOS implements the specific DOSBox `IPXNET` UDP protocol rather
than merely a generic IPX-in-UDP encapsulation. The easiest first target is for
RetroOS to be a client of a DOSBox server:

```text
DOSBox:  IPXNET STARTSERVER 21300
RetroOS: connect to <dosbox-host>:21300
```

RetroOS would open UDP, perform the DOSBox registration handshake, receive the
virtual IPX network/node address assigned by the server, exchange packets using
the same framing and broadcast rules, and deliver received packets to its DOS
IPX service with the expected asynchronous completion behaviour. DOSBox's IPX
layer itself presents an IPX interrupt service at `INT 7Ah`.

Keep the DOS-facing service separate from selectable transports:

```text
RetroOS DOS IPX service
 |- DOSBox-IPXNET UDP transport
 |- RetroOS-native relay transport
 `- optional physical Ethernet/IPX transport
```

The initial acceptance test should be a real mixed session: one DOSBox and one
RetroOS instance run the same IPX multiplayer game, discover one another, and
exchange normal and broadcast game packets. Match the DOSBox protocol by
independent implementation and testing rather than copying its source
indiscriminately; licensing and packet-level compatibility should both be
reviewed.

Do not expose an unauthenticated DOSBox-compatible server directly to the
Internet. Use a firewall or VPN for the first version, then add an authenticated
RetroOS relay or rendezvous service without changing the DOS-side IPX ABI.

---

**Q:** If Windows 95 is not possible with RetroOS's current abstraction because it is not a full VM, is Windows 3.11 also out of reach?

**A:**

Windows 3.11 does not run on the current DOS personality, but it is a much more
realistic future target than Windows 95. It is principally a 16-bit DOS-era
system, yet it is still more than an ordinary DOS application. It expects a
substantially fuller DOS and BIOS environment, starts its own protected-mode
environment, manages DOS applications and drivers, and relies on historical
memory, timer, display, input, disk, interrupt, and exception conventions.

The current DPMI-related compatibility infrastructure is useful groundwork,
but it does not by itself provide the protected-mode memory management, task
switching, virtual-DOS-machine-style behaviour, interrupt handling, and driver
paths that Windows 3.11 standard and enhanced modes expect.

Consequently, Windows 3.11 is not a matter of adding a few missing DOS interrupt
calls. It could plausibly be approached as a dedicated, richer Windows 3.x-capable
DOS personality without requiring a hardware-virtualized full PC VM. It would
remain a major compatibility project, but is substantially less demanding than
Windows 95's later machine and virtual-machine-manager expectations.

A sensible progression is:

```text
targeted DOS games and protected DOS extenders
  -> richer DOS and BIOS compatibility
  -> Windows 3.x standard-mode experiments
  -> Windows 3.x enhanced-mode support
  -> much later: Windows 95-style machine/VMM compatibility
```

The first experiment should be a diagnostic one: start `WIN.COM` and record the
first missing DOS, BIOS, protected-mode, or driver assumption. That determines
whether the current DOS model can be extended incrementally or whether Windows
3.x needs a separate, more machine-like personality.

---

**Q:** Can RetroOS use the D945GSEJT's GMA 950 2D/3D hardware for faster VGA-style graphics, or later emulate an accelerator such as a 3dfx Voodoo card?

**A:**

Potentially, but these are three very different projects. The GMA 950 is a real
integrated 2D, 3D, and display engine in the Intel 945G-family graphics and
memory-controller hub. RetroOS currently treats graphics as legacy VGA or as a
firmware-provided linear framebuffer: it software-renders the emulated VGA
frame and copies it to the framebuffer, with dirty-frame avoidance and
write-combining already considered.

The sensible possibilities are:

| Goal | Feasibility | Recommended approach |
|---|---|---|
| Faster RetroOS VGA/framebuffer presentation | Good | First optimize CPU-side rendering and copying. |
| Use the GMA 950 2D blitter | Technically possible | Requires a substantial Intel graphics driver. |
| Use GMA 950 as a Voodoo/Glide accelerator | Possible only through translation | A separate, major compatibility project. |

For the first goal, likely wins are dirty rectangles rather than full-frame
renders, write-combining framebuffer mappings, efficient scaling/copying,
possible integer/SSE-era optimization, and avoiding conversion of unchanged
pixels. For small DOS resolutions such as text mode and 320x200 Mode 13h, GPU
submission and synchronization overhead may exceed the cost of a well-written
CPU copy.

Using the actual GMA 950 2D engine needs a real Intel 9xx-generation graphics
driver: PCI discovery, graphics aperture and memory setup, modesetting and
scanout, command-ring and BLT submission, buffer allocation, fences, reset and
recovery, and safe coexistence with BIOS VGA state. A Linux DDE route is
theoretically possible but is much harder than NIC or USB DDE because Linux
graphics code brings DRM/GEM memory management, modesetting, synchronization,
and user-facing API assumptions. It should not be an early DDE target.

A Voodoo card is not directly compatible with the GMA 950. A DOS game expects
Voodoo registers/FIFO behaviour or the Glide API, so RetroOS must emulate that
device or translate the API:

```text
DOS Glide/Voodoo game
  -> virtual Voodoo or Glide compatibility layer
  -> RetroOS rendering backend
     |- CPU software renderer
     `- optional future GMA 950 backend
```

The initial renderer should be software-based; using the GMA later would be an
optimization, not the compatibility mechanism. Therefore the recommended order
is to improve software VGA/framebuffer presentation first, complete the generic
USB and network DDE work, experiment with a narrow GMA display/2D path only if
profiling proves copying is a bottleneck, and treat Voodoo/Glide support as a
separate later project.
