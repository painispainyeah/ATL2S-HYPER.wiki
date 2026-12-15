# ATL2S HYPER

**The x86-64 UEFI edition of the ATL2S operating-system family.**

ATL2S HYPER is a custom 64-bit operating system built around a native kernel, UEFI boot environment, A2FS filesystem, and A2EX executable format.

This wiki documents its architecture, internal subsystems, development environment, and implementation.

> **Current status:** 0.2.0-dev  
> **Architecture:** x86-64  
> **Boot mode:** UEFI  
> **Kernel:** Freestanding C++ and Assembly

---

## Documentation

### 1. Architecture

- [[System Architecture](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Architecture)](Architecture)
- [[Kernel and Userspace](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Kernel-and-Userspace)](Kernel-and-Userspace)
- [[UEFI Boot Process](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Architecture#boot-path)](Architecture#boot-path)

### 2. Kernel and System

- [[Kernel Architecture](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Kernel-and-Userspace)](Kernel-and-Userspace)
- [[Ring 3 and Application Execution](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Kernel-and-Userspace#ring-3-execution)](Kernel-and-Userspace#ring-3-execution)
- [[System Call Interface](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Kernel-and-Userspace#syscall-interface)](Kernel-and-Userspace#syscall-interface)

### 3. Storage and Filesystems

- [[Storage Architecture](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Storage-and-Shell)](Storage-and-Shell)
- [[A2FS Filesystem](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Storage-and-Shell#a2fs)](Storage-and-Shell#a2fs)
- [[Shell and Commands](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Storage-and-Shell#shell-commands)](Storage-and-Shell#shell-commands)

### 4. Development

- [[Build Environment](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Development)](Development)
- [[Building HYPER](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Development#build)](Development#build)
- [[Running HYPER in QEMU](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Development#run-in-qemu)](Development#run-in-qemu)
- [[Development Guidelines](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Development#development-principles)](Development#development-principles)

---

## Technical Specifications

The following documents contain the detailed specifications and interface definitions.

- [[A2BP Boot Protocol](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2BP-BOOT-PROTOCOL.md)](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2BP-BOOT-PROTOCOL.md)
- [[A2FS 1.0 Specification](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2FS-1.0.md)](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2FS-1.0.md)
- [[A2EX 1.0 Specification](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2EX-1.0.md)](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2EX-1.0.md)

For host-side utilities and application development:

- [[ATL2S Shared Tools](https://github.com/painispainyeah/ATL2S-Shared-Tools)](https://github.com/painispainyeah/ATL2S-Shared-Tools)
- [[HYPER SDK Documentation](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/HYPER-SDK.md)](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/HYPER-SDK.md)
- [[A2FS Host Tools](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/A2FS-HOST-TOOLS.md)](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/A2FS-HOST-TOOLS.md)

---

## Repository

[[ATL2S-HYPER on GitHub](https://github.com/painispainyeah/ATL2S-HYPER)](https://github.com/painispainyeah/ATL2S-HYPER)

The source repository contains the bootloader, kernel, architecture-specific code, drivers, filesystem implementation, shell, and build system.

## Development Roadmap

Development is tracked through GitHub Issues.

[[View HYPER Issues](https://github.com/painispainyeah/ATL2S-HYPER/issues)](https://github.com/painispainyeah/ATL2S-HYPER/issues)

The project is under active development. Features documented as planned or experimental should not be assumed to be complete.

---

*ATL2S HYPER is part of the ATL2S operating-system family.*