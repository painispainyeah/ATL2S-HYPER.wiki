# Build and Boot

## Build environment

The current Makefile targets a Linux x86-64 build environment with:

- GNU Make
- x86-64 GNU C++ compiler and binutils
- GNU-EFI headers and libraries
- NASM-compatible assembler for assembly sources
- `parted`, `dosfstools`, and `mtools` for image creation
- QEMU x86-64 and OVMF for emulation

Debian/Ubuntu packages:

```bash
sudo apt update
sudo apt install build-essential g++-x86-64-linux-gnu \
  binutils-x86-64-linux-gnu gnu-efi nasm parted dosfstools \
  mtools qemu-system-x86 ovmf
```

The Makefile currently expects GNU-EFI files under `/usr/include/efi` and `/usr/lib`. OVMF firmware paths vary by distribution.

## Compile

```bash
git clone https://github.com/painispainyeah/ATL2S-HYPER.git
cd ATL2S-HYPER

make clean
make -j"$(nproc)"
```

Main outputs:

```text
build/
├── BOOTX64.EFI
└── HYPER.KRN
```

The default `all` target also builds the A2FS host utilities.

## Recommended QEMU launcher

```bash
./runhyper.sh
```

The launcher builds HYPER, creates a 64 MiB FAT EFI image, installs `BOOTX64.EFI` at `EFI/BOOT/BOOTX64.EFI`, installs `HYPER.KRN` at the ESP root, and starts QEMU with OVMF. If `build/A2FS.img` already exists, it attaches it as the data disk.

The script expects OVMF files at:

```text
/usr/share/OVMF/OVMF_CODE_4M.fd
/usr/share/OVMF/OVMF_VARS_4M.fd
```

## Alternative image builder

`buildhyper.sh` is a separate build/ESP-image script. It creates a GPT-style ESP image and supports an optional `--run` argument. Its output and behavior differ from `runhyper.sh`; consult the script itself before choosing it.

## A2FS test image

The A2FS host formatter is built by the normal HYPER build. A typical 64 MiB test volume can be created with:

```bash
formats/A2FS/build/a2fs-mkfs build/A2FS.img 64
```

Keep test volumes disposable. The kernel and host utility are experimental and do not provide journal-based crash recovery.

## Clean

```bash
make clean
```

This removes `build/` and the A2FS host-tool build output. Back up any disk images you want to keep first.
