# Storage and A2FS

## Storage stack

The current HYPER storage path consists of:

1. Block-device abstraction.
2. ATA PIO support and initialization.
3. A2FS kernel driver.
4. Shell commands and userspace filesystem syscalls.

The documented development target is QEMU with an ATA-backed data disk. The presence of ATA PIO code does not imply support for arbitrary SATA/AHCI, NVMe, USB, or physical storage controllers.

## Mounting

The shell exposes:

```text
a2fs
a2fs mount
a2fs unmount
```

Filesystem commands require a successfully mounted A2FS volume. The runtime mount path validates the superblock and rejects a volume marked `RecoveryRequired`.

## A2FS 1.0 draft

The current format design includes:

- 4096-byte blocks.
- 64-bit physical block addresses.
- 128-byte inode records.
- Two inline extents per inode, with a proposed external extent-tree design.
- UTF-8, case-preserving names up to 255 bytes.
- Primary and backup superblocks with CRC32C.
- No journal in version 1.0.

## Implementation versus format design

The on-disk draft is broader than the current kernel driver. Current file read/write and directory paths have restrictions around multiple extents and extent-tree-backed files/directories. Do not infer full support for the format's proposed external extent tree from the specification alone.

The prototype implements CRC32C for superblock copies. It does not currently claim per-block checksums for every inode, directory, bitmap, or extent-tree block.

## Crash behavior

A writable mount marks the volume dirty. A successful unmount flushes changes and marks it clean. This is not transactional crash safety. A2FS 1.0 has no journal, and forced shutdown during metadata changes can leave inconsistent structures.

Back up images before host-side or kernel-side writes. Use disposable test images.

## Host-side image utility

The separate [Shared Tools A2FS host utility](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/A2FS-HOST-TOOLS.md) can inspect, list, import, extract, create directories, and remove entries from an image. It edits image structures directly and is not a mounted filesystem driver or general repair tool.

## FAT32

FAT32 is a separate planned filesystem driver. It is not the A2FS format and is not currently implemented as a HYPER filesystem driver.
