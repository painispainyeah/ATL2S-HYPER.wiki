# Shell and Commands

The HYPER shell is compiled into the kernel. It is not itself a separate Ring 3 process. It calls kernel-side console, A2FS, copy, deletion, and program-loading routines.

## Fixed buffers

- Command line: 256 bytes.
- File read buffer: 4096 bytes.
- Application package buffer: 256 KiB.
- A2FS paths are limited by the filesystem and shell's fixed path buffers.

## Commands

| Command | Purpose |
|---|---|
| `help` | Show command help |
| `about` | Show edition information |
| `version` | Show version |
| `clear` | Clear the console |
| `echo TEXT` | Print text |
| `pwd` | Show current directory |
| `ls [PATH]` | List a directory |
| `cd [PATH]` | Change directory; bare `cd` returns to `/` |
| `mkdir PATH` | Create a directory |
| `rmdir PATH` | Remove a directory; non-empty trees require confirmation |
| `rmfil PATH` | Delete a file |
| `read PATH` | Read and print a file |
| `write PATH TEXT` | Create or overwrite a file |
| `cpy SOURCE DESTINATION` | Copy a file |
| `a2fs` | Show filesystem status |
| `a2fs mount` | Mount A2FS from the available ATA-backed device |
| `a2fs unmount` | Unmount A2FS |
| `./PROGRAM.a2ex` | Execute an A2EX package by path |
| `APPNAME` | Run `/src/APPNAME/APPNAME.a2ex` |
| `halt` | Halt the CPU |
| `reboot` | Call the current reboot callback |

The current HYPER reboot callback is a placeholder; hardware reboot is not implemented.

## Named applications

For a simple name containing letters, digits, `_`, or `-`, the shell resolves:

```text
APPNAME -> /src/APPNAME/APPNAME.a2ex
```

Examples:

```text
editor
a2cc
filemanager
```

No application names are hard-coded into the resolver. The matching package must exist on the mounted A2FS volume.

## Parser

The shell uses a small command parser, not a POSIX shell. It does not provide general quoting, pipes, environment variables, command chaining, or scripting. `write` treats the remainder of the command as file contents.
