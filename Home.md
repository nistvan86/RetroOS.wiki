Welcome to the RetroOS wiki!

## Development environment

- [[WSL2 Dev Environment Setup|WSL2-Dev-Environment-Setup]] — tested Ubuntu 24.04 WSL2 prerequisites, Bazelisk installation, build, and QEMU setup.

## Architecture

- [[Architecture Q&A|Architecture-QA]] — a bootstrap-style, living architecture discussion.

## TODO

- [[iPXE Network Driver Integration|iPXE-Network-Driver-Integration]] — research and staged design for using selected iPXE native NIC drivers as RetroOS Ethernet-frame backends.
- [[RetroOS Deterministic Audio Architecture|RetroOS-Deterministic-Audio-Architecture]]
- [[RetroOS Deterministic Audio - Minimal pilot with MPU-401|RetroOS-Deterministic-Audio-MPU401Validation]]

## Temporary hacks and mitigations
- [[PXE UNDI Raw Ethernet Kernel Logging|PXE-UNDI-Raw-Ethernet-Kernel-Logging]] — design, implementation evidence, and operating notes for the PXE/UNDI RLOG transport.

## D945GSEJT-specific investigations

- [[D945GSEJT Legacy BIOS GRUB HDD Layout|D945GSEJT-Legacy-BIOS-GRUB-HDD-Layout]] — retained FAT32-plus-ext4 image layout for legacy BIOSes that do not select the single-ext4 image as bootable.
- [[PXE UNDI Raw Ethernet Kernel Logging|PXE-UNDI-Raw-Ethernet-Kernel-Logging]] — this is a hack to make logging without RS232 and existing Network stack by piggybacking on the PXE UNDI hardware of the SEJT. Design, implementation evidence, and operating notes for the PXE/UNDI RLOG transport.
