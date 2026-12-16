# ATL2S HYPER

**The 64-bit x86-64, UEFI edition of the ATL2S operating-system family.**

HYPER is a freestanding operating system that boots as a native UEFI application, loads its own ELF64 kernel, and runs its own kernel, shell, storage stack, and initial Ring 3 application environment.

> **Status:** 0.2.0-dev · Experimental development system. Not production-ready.

## Implemented systems

- Native `BOOTX64.EFI` UEFI application.
- Loads `\HYPER.KRN` from the EFI System Partition.
- ELF64 x86-64 kernel segment loading.
- A2BP boot handoff with UEFI memory map and GOP framebuffer information.
- x86-64 GDT, TSS, IDT, interrupt entry, paging, and Ring 3 transition.
- `int 0x80` syscall interface.
- A2EX 1.0 validation and static ELF64 execution.
- ATA PIO block-device support and A2FS kernel driver.
- Kernel-resident shell with filesystem commands and application lookup.
- HYPER userspace examples, including a terminal editor.

## Read this first

1. [Build and Boot](Build-and-Boot)
2. [Architecture and Kernel](Architecture-and-Kernel)
3. [Shell and Commands](Shell-and-Commands)
4. [Ring 3, Syscalls and A2EX](Ring-3-Syscalls-and-A2EX)
5. [Storage and A2FS](Storage-and-A2FS)
6. [Known Limitations](Known-Limitations)

## ATL2S family

| Edition | Architecture | Firmware |
|---|---|---|
| [SQUARE](https://github.com/painispainyeah/ATL2S-SQUARE) | i386, 32-bit | Legacy BIOS |
| HYPER | x86-64, 64-bit | UEFI |

The editions share format conventions but have separate bootloaders, architecture-specific kernel code, syscall ABIs, and executable targets.

## Source of truth

See the [ATL2S-HYPER repository](https://github.com/painispainyeah/ATL2S-HYPER). The top-level Makefile defines the actual kernel build. The Shared Tools repository contains the host-side A2EX tools and SDK examples.
