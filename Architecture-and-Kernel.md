# Architecture and Kernel

## Platform contract

| Property | Current implementation |
|---|---|
| CPU | x86-64 |
| Firmware | UEFI |
| Boot application | `BOOTX64.EFI` |
| Kernel file | `\HYPER.KRN` at the ESP root |
| Kernel format | Little-endian ELF64, `EM_X86_64` |
| Display | UEFI GOP framebuffer |
| Memory handoff | UEFI memory map through A2BP |
| Userspace | Initial Ring 3 environment |

## Boot-to-kernel path

1. UEFI starts `EFI/BOOT/BOOTX64.EFI`.
2. The loader obtains the loaded-image and simple-filesystem protocols.
3. It opens `\HYPER.KRN` from the same EFI filesystem.
4. It validates and loads supported ELF64 `PT_LOAD` segments.
5. It obtains GOP framebuffer and UEFI memory-map information.
6. It exits UEFI boot services.
7. `bootloader/handoff.S` establishes the kernel entry environment and transfers control.
8. The kernel receives the `A2BootInfo*` in `RDI`.
9. `kernel/entry.cpp` validates A2BP signature, version, platform and boot mode, initializes storage, then calls `kernel_main`.

The bootloader currently limits the kernel file to 16 MiB and processes at most 64 program headers.

## Kernel components

| Source | Responsibility |
|---|---|
| `kernel/entry.cpp` | Validate A2BP and enter kernel initialization |
| `kernel/core/` | Kernel main flow and framebuffer console |
| `kernel/arch/x86_64/gdt.cpp` | GDT and TSS |
| `kernel/arch/x86_64/idt.cpp`, `isr.S` | IDT and interrupt entry |
| `kernel/arch/x86_64/ring3.cpp` | User mappings and ELF64 loading |
| `kernel/arch/x86_64/syscall.cpp` | Syscall dispatcher |
| `kernel/arch/x86_64/syscall_entry.S` | Syscall entry/return assembly |
| `kernel/drivers/storage/` | Block device, ATA PIO and A2FS |
| `drivers/keyboard.cpp` | Keyboard input |
| `system/shell/` | Shell and application execution |

The Makefile is authoritative for which translation units are linked into `HYPER.KRN`.

## A2BP handoff

A2BP v1 is a packed 72-byte structure. HYPER identifies itself as platform 2 and boot mode 2 (UEFI). It supplies the UEFI memory map and GOP framebuffer fields. SQUARE uses platform 1 and BIOS mode 0.

## Kernel build assumptions

The kernel is freestanding. The Makefile disables exceptions, RTTI, stack protector, PIC/PIE, compiler builtins, unwind tables, the x86-64 red zone, and MMX/SSE/SSE2 code generation. It uses the small code model and does not link a hosted runtime.

## Boundaries

The current architecture is an experimental kernel with a single initial userspace environment. It is not a complete general-purpose process system, and the existence of GDT/TSS/IDT/paging code does not imply full hardware or process isolation support.
