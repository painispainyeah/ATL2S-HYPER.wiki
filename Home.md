<html>
<body>
<!--StartFragment--><h1><span>ATL2S HYPER</span></h1><p><strong><span>The x86-64 UEFI edition of the ATL2S operating-system family.</span></strong></p><p><span>ATL2S HYPER is a custom 64-bit operating system built around a native kernel, UEFI boot environment, A2FS filesystem, and A2EX executable format.</span></p><p><span>This wiki documents its architecture, kernel subsystems, development environment, and implementation.</span></p>
Property | Value
-- | --
Version | 0.2.0-dev
Architecture | x86-64
Boot mode | UEFI
Kernel | Freestanding C++ and Assembly

<div><hr></div><h2><span>Wiki Documentation</span></h2><h3><span>Architecture</span></h3><ul><li><p><a href="Architecture"><span>System Architecture</span></a></p></li><li><p><a href="Architecture#boot-path"><span>UEFI Boot Process</span></a></p></li></ul><h3><span>Kernel and Userspace</span></h3><ul><li><p><a href="Kernel-and-Userspace"><span>Kernel Architecture</span></a></p></li><li><p><a href="Kernel-and-Userspace#ring-3-execution"><span>Ring 3 and Application Execution</span></a></p></li><li><p><a href="Kernel-and-Userspace#syscall-interface"><span>System Call Interface</span></a></p></li></ul><h3><span>Storage and Shell</span></h3><ul><li><p><a href="Storage-and-Shell"><span>Storage Architecture</span></a></p></li><li><p><a href="Storage-and-Shell#a2fs"><span>A2FS Filesystem</span></a></p></li><li><p><a href="Storage-and-Shell#shell-commands"><span>Shell and Commands</span></a></p></li></ul><h3><span>Development</span></h3><ul><li><p><a href="Development"><span>Development Environment</span></a></p></li><li><p><a href="Development#build"><span>Building HYPER</span></a></p></li><li><p><a href="Development#run-in-qemu"><span>Running HYPER in QEMU</span></a></p></li><li><p><a href="Development#development-principles"><span>Development Guidelines</span></a></p></li></ul><div><hr></div><h2><span>Technical Specifications</span></h2><p><span>Detailed specifications and interface definitions are maintained in the source repository.</span></p><ul><li><p><a href="https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2BP-BOOT-PROTOCOL.md"><span>A2BP Boot Protocol</span></a></p></li><li><p><a href="https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2FS-1.0.md"><span>A2FS 1.0 Specification</span></a></p></li><li><p><a href="https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2EX-1.0.md"><span>A2EX 1.0 Specification</span></a></p></li></ul><h3><span>Shared Development Tools</span></h3><ul><li><p><a href="https://github.com/painispainyeah/ATL2S-Shared-Tools"><span>ATL2S Shared Tools Repository</span></a></p></li><li><p><a href="https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/HYPER-SDK.md"><span>HYPER SDK Documentation</span></a></p></li><li><p><a href="https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/A2FS-HOST-TOOLS.md"><span>A2FS Host Tools</span></a></p></li></ul><div><hr></div><h2><span>Source Repository</span></h2><p><a href="https://github.com/painispainyeah/ATL2S-HYPER"><span>ATL2S-HYPER on GitHub</span></a></p><p><span>The source repository contains the bootloader, kernel, architecture-specific code, drivers, filesystem implementation, shell, and build system.</span></p><h2><span>Development</span></h2><p><span>Development tasks and planned improvements are tracked through GitHub Issues.</span></p><p><a href="https://github.com/painispainyeah/ATL2S-HYPER/issues"><span>View HYPER Issues</span></a></p><p><span>The project is under active development. Features documented as planned or experimental should not be assumed to be complete.</span></p><div><hr></div><p><em><span>ATL2S HYPER is part of the ATL2S operating-system family.</span></em></p><!--EndFragment-->
</body>
</html># ATL2S HYPER

**The x86-64 UEFI edition of the ATL2S operating-system family.**

ATL2S HYPER is a custom 64-bit operating system built around a native kernel, UEFI boot environment, A2FS filesystem, and A2EX executable format.

This wiki documents its architecture, kernel subsystems, development environment, and implementation.

| Property | Value |
|---|---|
| Version | 0.2.0-dev |
| Architecture | x86-64 |
| Boot mode | UEFI |
| Kernel | Freestanding C++ and Assembly |

---

## Wiki Documentation

### Architecture
- [[System Architecture](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Architecture)](Architecture)
- [[UEFI Boot Process](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Architecture#boot-path)](Architecture#boot-path)

### Kernel and Userspace
- [[Kernel Architecture](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Kernel-and-Userspace)](Kernel-and-Userspace)
- [[Ring 3 and Application Execution](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Kernel-and-Userspace#ring-3-execution)](Kernel-and-Userspace#ring-3-execution)
- [[System Call Interface](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Kernel-and-Userspace#syscall-interface)](Kernel-and-Userspace#syscall-interface)

### Storage and Shell
- [[Storage Architecture](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Storage-and-Shell)](Storage-and-Shell)
- [[A2FS Filesystem](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Storage-and-Shell#a2fs)](Storage-and-Shell#a2fs)
- [[Shell and Commands](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Storage-and-Shell#shell-commands)](Storage-and-Shell#shell-commands)

### Development
- [[Development Environment](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Development)](Development)
- [[Building HYPER](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Development#build)](Development#build)
- [[Running HYPER in QEMU](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Development#run-in-qemu)](Development#run-in-qemu)
- [[Development Guidelines](https://github.com/painispainyeah/ATL2S-HYPER/wiki/Home/Development#development-principles)](Development#development-principles)

---

## Technical Specifications

Detailed specifications and interface definitions are maintained in the source repository.

- [[A2BP Boot Protocol](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2BP-BOOT-PROTOCOL.md)](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2BP-BOOT-PROTOCOL.md)
- [[A2FS 1.0 Specification](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2FS-1.0.md)](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2FS-1.0.md)
- [[A2EX 1.0 Specification](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2EX-1.0.md)](https://github.com/painispainyeah/ATL2S-HYPER/blob/main/documentation/A2EX-1.0.md)

### Shared Development Tools

- [[ATL2S Shared Tools Repository](https://github.com/painispainyeah/ATL2S-Shared-Tools)](https://github.com/painispainyeah/ATL2S-Shared-Tools)
- [[HYPER SDK Documentation](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/HYPER-SDK.md)](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/HYPER-SDK.md)
- [[A2FS Host Tools](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/A2FS-HOST-TOOLS.md)](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/A2FS-HOST-TOOLS.md)

---

## Source Repository

[[ATL2S-HYPER on GitHub](https://github.com/painispainyeah/ATL2S-HYPER)](https://github.com/painispainyeah/ATL2S-HYPER)

The source repository contains the bootloader, kernel, architecture-specific code, drivers, filesystem implementation, shell, and build system.

## Development

Development tasks and planned improvements are tracked through GitHub Issues.

[[View HYPER Issues](https://github.com/painispainyeah/ATL2S-HYPER/issues)](https://github.com/painispainyeah/ATL2S-HYPER/issues)

The project is under active development. Features documented as planned or experimental should not be assumed to be complete.

---

*ATL2S HYPER is part of the ATL2S operating-system family.*