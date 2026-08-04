# WSL2 Dev Environment Setup

Project-local research and build notes maintained during RetroOS bring-up.

This is the short, tested path used to prepare the minimal Ubuntu image and
start building `/home/user/RetroOS`.

## 1. Refresh Ubuntu packages

```bash
sudo apt-get update
```

## 2. Install the build prerequisites

```bash
sudo apt-get install -y \
  build-essential clang lld binutils nasm e2fsprogs python3 \
  vim-common git curl ca-certificates unzip zip xz-utils
```

These provide the host C/C++ compiler, Clang/LLD, GNU linker and `objcopy`,
NASM, `mkfs.ext4`, Python, `xxd`, and download/archive utilities.

Rust and Cargo do not need to be installed separately. Bazel downloads the
Rust nightly and target toolchains pinned by the project.

## 3. Install Bazelisk

Install the official `bazelisk-linux-amd64` release as:

```text
/usr/local/bin/bazelisk
```

The tested Bazelisk version is `v1.29.0`. The repository's `.bazelversion`
selects Bazel `7.4.1`.

Verify:

```bash
cd /home/user/RetroOS
bazelisk --version
```

Expected output:

```text
bazel 7.4.1
```

## 4. First build

Start with the bootloader:

```bash
cd /home/user/RetroOS
bazelisk build //boot:bootloader_bin
```

The first invocation downloads several pinned Bazel and Rust toolchains and
can take a while. Later builds reuse the Bazel cache.

Confirmed result:

```text
bazel-bin/boot/bootloader.bin
```

The first build completed successfully. It took about 22 minutes in this
environment because downloads from `static.rust-lang.org` were unusually
slow; the actual compile and link actions took only seconds. Bazel caches the
downloaded toolchains for later builds.

## 5. Build the kernel

```bash
cd /home/user/RetroOS
bazelisk build //kernel:kernel_elf
```

Confirmed result:

```text
bazel-bin/kernel/kernel.elf
```

The first kernel build completed successfully in about 26 minutes. Most of
that time was spent downloading the pinned Rust nightly host and
`i686-unknown-linux-musl` target components from `static.rust-lang.org`.
Bazel then completed 289 build actions without errors.

## 6. Build the bootable disk image

```bash
cd /home/user/RetroOS
bazelisk build //:image
```

This creates the open-source bootable disk image at:

```text
bazel-bin/image.bin
```

The image build completed successfully in about 2 minutes 40 seconds. It
downloaded the remaining pinned Rust nightly components for the
`x86_64-unknown-linux-musl` target, then completed 131 build actions. The
linker and Rust compiler printed warnings, but there were no errors.

## 7. Install QEMU

```bash
sudo apt-get install -y qemu-system-x86
```

Verified:

```text
QEMU emulator version 8.2.2
```

Both `qemu-system-i386` and `qemu-system-x86_64` are available. The normal
graphical launcher was verified with:

```bash
cd /home/user/RetroOS
./run.sh qemu
```

The command booted successfully into DOS Navigator. The kernel initialized
storage, mounted the ext4 root and `/host`, and reached its event loop.

## 8. Install 86Box for faithful legacy BIOS/VGA testing

Use 86Box when validating the legacy BIOS, VGA, and Sound Blaster paths. QEMU
is useful for rapid iteration, but its legacy VGA emulation is not the
reference path for RetroOS.

### AppImage runtime

Install FUSE first; the Linux AppImage needs `fusermount` to mount itself:

```bash
sudo apt-get install -y fuse
```

Download the official x86_64 86Box AppImage from the
[86Box releases](https://github.com/86Box/86Box/releases), then place it
where the RetroOS launcher looks first:

```bash
mkdir -p ~/bin
mv 86Box-Linux-x86_64-*.AppImage ~/bin/86Box.AppImage
chmod +x ~/bin/86Box.AppImage
```

### Required machine ROM set

The AppImage bundles the emulator and optional assets, but **not** the machine
ROM set. Download the matching release from
[86Box/roms](https://github.com/86Box/roms/releases) and install its contents
under the standard Linux location:

```text
~/.local/share/86Box/roms/
```

For example, for an archive extracted to a single top-level directory:

```bash
mkdir -p ~/.local/share/86Box
mv extracted-romset-directory ~/.local/share/86Box/roms
```

The RetroOS 86Box profile uses the ASUS TX97 machine, so the ROM tree must
contain `machines/tx97`. Keep the emulator AppImage and ROM set on matching
release versions.

### Build and boot the GRUB HDD image

```bash
cd /home/user/RetroOS
bazelisk build //:image_grub
./run.sh 86box -i grubhdd
```

The launcher creates `~/.local/share/86Box/RetroOS/`, copies the image there
as a private `disk.img`, and creates an 86Box configuration with IDE storage,
TX97/Pentium hardware, VGA, and SB16. The Bazel image remains unchanged.

Under WSLg, the launcher forces `QT_QPA_PLATFORM=xcb` for XWayland. Warnings
about optional GameMode, Vulkan, or PipeWire backends do not prevent the
emulator from running when the window appears.

## Current status

- Prerequisite installation: succeeded
- Bazelisk and Bazel 7.4.1 verification: succeeded
- `//boot:bootloader_bin`: succeeded
- `//kernel:kernel_elf`: succeeded
- `//:image`: succeeded
- Bootable image: `bazel-bin/image.bin`
- QEMU 8.2.2 installation and verification: succeeded
- Normal graphical/audio boot with `./run.sh qemu`: succeeded
- Creator GRUB HDD image (`//:image_grub`): succeeded
- 86Box 6.0 AppImage + matching ROM set: installed and booted successfully
  through `./run.sh 86box -i grubhdd`
- Wolfenstein MIDI playback: user-verified
- Hosted executable build:
  `bazelisk build //kernel:retroos-host --platforms=@platforms//host` succeeded
- Hosted executable: `bazel-bin/kernel/retroos-host`
- Final `test/run_all.sh` result: 2 passed, 0 failed, 3 skipped
- `hosted_games` passed: DN, Digger, Doom, SB protocol/discovery, GUS, and
  PC-speaker checks all succeeded
- `dpmi_hx` passed: the HX DPMI 0.90 probe completed without a crash
- `hosted_diff` skipped because `/dev/kvm` is unavailable
- `dpmi_smoke` and `dark_smoke` skipped because `apps-proprietary` is absent
- Required build and locally supported validation steps: complete
