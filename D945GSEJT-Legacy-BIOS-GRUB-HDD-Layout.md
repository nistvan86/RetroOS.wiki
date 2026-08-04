# D945GSEJT Legacy BIOS GRUB HDD Layout

## Purpose

Keep a bootable RetroOS HDD-image layout for the Intel D945GSEJT's legacy
BIOS. This is a compatibility fallback for firmware that did not recognise the
earlier single-ext4 GRUB disk image as bootable.

## Observed constraint

The board's legacy BIOS could fail to find a bootable disk when GRUB and the
RetroOS root lived only in an ext4 partition, even though the image had a valid
MBR and embedded BIOS GRUB. The practical requirement was an explicitly
bootable partition with a conventional filesystem the BIOS recognises during
its boot-device scan.

This is a firmware boot-selection issue, before GRUB and RetroOS run; it is not
an ext4 or kernel-filesystem problem.

## Compatible layout

The retained image builder uses an MBR disk with two partitions:

| Partition | Size / type | Contents / role |
| --- | --- | --- |
| 1 | 64 MiB FAT32, active/bootable | BIOS GRUB, its configuration, and `/boot/retroos/kernel.elf` |
| 2 | ext4 | RetroOS extras and persistent C: data |

GRUB is installed as `i386-pc` BIOS GRUB on the disk. The active FAT32 first
partition is deliberate: it provides the legacy-BIOS-visible boot target; it
is not required by RetroOS after the kernel is loaded.

## When to use it

Use this alternate image layout when validating a D945GSEJT boot from local
IDE/SATA media, or any similarly old BIOS that skips the upstream single-ext4
image. It is also useful for reproducing BIOS/VGA boot behaviour in QEMU.

The creator's current master has its own GRUB HDD image builder with a simpler
single-ext4 layout. Prefer that general-purpose tool when the target firmware
boots it. Keep the FAT32-plus-ext4 variant only as the legacy-BIOS fallback.

The D945GSEJT PXE workflow does not use either HDD-image layout.

## Historical branch helpers

The branch-local helpers that implement this layout were:

- `tools/build_grub_hdd_image.sh` — creates the new image; requires `sudo` for
  loop devices, filesystems, and BIOS-GRUB installation.
- `tools/update_grub_hdd_kernel.sh` — replaces the kernel in the FAT boot
  partition without rebuilding the image.
- `run_grub_hdd.sh` — launches the image in BIOS QEMU.

These helpers use `/boot/retroos/kernel.elf` on the FAT partition, unlike the
upstream builder's `/boot/kernel.elf` on ext4, so their layouts are not
interchangeable without adaptation.
