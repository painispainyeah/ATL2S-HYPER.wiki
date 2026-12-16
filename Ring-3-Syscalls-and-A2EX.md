# Ring 3, Syscalls and A2EX

## Userspace memory

The current x86-64 userspace implementation maps:

| Region | Virtual address | Size |
|---|---:|---:|
| User executable | `0x40000000` | 2 MiB |
| User stack | `0x40200000` | 64 KiB |

The current implementation establishes a single initial user mapping. It is not a full multi-process virtual-memory system.

## ELF64 loader

The runtime accepts a restricted ELF executable:

- ELF64, little-endian.
- `ET_EXEC`.
- `EM_X86_64`.
- Valid ELF header and complete program-header table.
- Loadable segments must fit in the 2 MiB user image.
- Entry point must be inside an executable loadable segment.
- `PT_DYNAMIC` and `PT_INTERP` are rejected.

The program image and stack are cleared before loading. Dynamic linking and external interpreters are unsupported.

## A2EX 1.0

A2EX is a 64-byte package header followed by an ELF payload. HYPER requires architecture ID **2** (`X86_64`), ABI version 1, payload offset 64, flags 0, and valid CRC32C checksums for both header and payload.

Build the host utilities in [ATL2S-Shared-Tools](https://github.com/painispainyeah/ATL2S-Shared-Tools):

```bash
make -C formats/A2EX
formats/A2EX/build/a2ex-pack --arch hyper app.elf app.a2ex
formats/A2EX/build/a2ex-inspect app.a2ex
```

The HYPER shell reads packages into a 256 KiB buffer. The runtime's 2 MiB user-image limit is a separate constraint.

A package passing the packer's checks does not guarantee that the application uses the syscall ABI correctly or will execute successfully.

## Syscall convention

Applications invoke `int $0x80`.

- `RAX`: syscall number and return value.
- `RDI`, `RSI`, `RDX`: arguments.
- Return values are in `RAX`.

| Number | Operation | Arguments | Return |
|---:|---|---|---|
| 0 | Exit | `RDI = exit code` | Returns to shell |
| 1 | Write terminal | `RDI = buffer`, `RSI = byte length` | Bytes written |
| 2 | Read keyboard | None | Key value; Ctrl+C aborts current program |
| 3 | Read A2FS file | `RDI = path`, `RSI = buffer`, `RDX = capacity` | Bytes read or negative error |
| 4 | Write A2FS file | `RDI = path`, `RSI = buffer`, `RDX = length` | 0 or negative error |
| 5 | Set terminal cursor | `RDI = x`, `RSI = y` | 0 |
| 6 | Clear terminal | None | 0 |
| 7 | Get terminal columns | None | Column count |
| 8 | Get terminal rows | None | Row count |

The current kernel checks that user pointers and buffers remain inside the configured user address range. Filesystem syscalls operate on A2FS paths.

## SDK examples

The Shared Tools repository contains HYPER `hello` and `editor` examples under `SDK/examples/HYPER/`. The editor uses keyboard, cursor, terminal-dimension, and A2FS syscalls. Its document buffer is fixed-size.

The original A2CC source under `SDK/examples/HYPER/a2cc-original/` is experimental/archival code. It is not built by the Shared Tools root Makefile and should not be treated as a supported general-purpose compiler.
