Welcome to the RetroOS wiki!

## Development environment

- [[WSL2 Dev Environment Setup|WSL2-Dev-Environment-Setup]] — tested Ubuntu 24.04 WSL2 prerequisites, Bazelisk installation, build, and QEMU setup.

## Architecture

- [[Architecture Q&A|Architecture-QA]] — a bootstrap-style, living architecture discussion.

## Planned major features, refactors
- [[iPXE Network Driver Integration|iPXE-Network-Driver-Integration]] — research and staged design for using selected iPXE native NIC drivers as RetroOS Ethernet-frame backends.
- [[RetroOS Deterministic Audio Architecture|RetroOS-Deterministic-Audio-Architecture]]
- [[RetroOS Deterministic Audio - Minimal pilot with MPU-401|RetroOS-Deterministic-Audio-MPU401Validation]]

## Temporary hacks and mitigations
- [[PXE UNDI Raw Ethernet Kernel Logging|PXE-UNDI-Raw-Ethernet-Kernel-Logging]] — design, implementation evidence, and operating notes for the PXE/UNDI RLOG transport.

## D945GSEJT-specific investigations

- [[D945GSEJT HDA Jack Sensing|D945GSEJT-HDA-Jack-Sensing]] — research for jack-aware automatic output routing and OSD route selection.
- [[D945GSEJT Native VBE Exit Restore|D945GSEJT-Native-VBE-Exit-Restore]] — diagnosis and restoration plan for returning from native VBE applications to text mode.
- [[D945GSEJT VBE Mode Info Investigation|D945GSEJT-VBE-Mode-Info-Investigation]] — analysis of the BIOS `INT 10h AX=4F01h` mode-information response.
- [[D945GSEJT Legacy BIOS GRUB HDD Layout|D945GSEJT-Legacy-BIOS-GRUB-HDD-Layout]] — retained FAT32-plus-ext4 image layout for legacy BIOSes that do not select the single-ext4 image as bootable.
