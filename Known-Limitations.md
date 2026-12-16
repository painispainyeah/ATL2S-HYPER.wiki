# Known Limitations

## Firmware and hardware

- UEFI boot only; no BIOS boot path in HYPER.
- The bootloader expects `\HYPER.KRN` at the EFI System Partition root.
- The documented development environment is QEMU/OVMF.
- ATA PIO is narrow storage-controller support, not general SATA/AHCI/NVMe support.
- Physical hardware compatibility is not established broadly.

## Kernel and userspace

- Experimental kernel; not production-ready.
- Initial Ring 3 memory is fixed at 2 MiB plus a 64 KiB stack.
- No complete scheduler, dynamic linker, or general process model is documented.
- A2EX accepts a restricted static ELF64 `ET_EXEC` subset.
- No conventional libc, C++ standard library, dynamic linker, or external interpreter.
- Syscall ABI is experimental and may change.
- Reboot callback is currently a placeholder.

## Storage

- A2FS 1.0 is a draft with no journal.
- The kernel driver supports a narrower subset than the complete format design, particularly around multiple extents and external extent trees.
- No general-purpose A2FS consistency checker is provided.
- FAT32 driver is planned, not implemented.

## Documentation/code discrepancies

- The UEFI loader opens `\HYPER.KRN` at the ESP root. Shared Tools' boot-contract page currently describes `\ATL2S\HYPER.KRN`, which does not match the loader.
- The HYPER SDK documentation contains stale references to an `a2cc-workaround` directory that is not present in the current Shared Tools tree.
- The HYPER examples live under `SDK/examples/HYPER/`, not directly under `SDK/examples/`.
