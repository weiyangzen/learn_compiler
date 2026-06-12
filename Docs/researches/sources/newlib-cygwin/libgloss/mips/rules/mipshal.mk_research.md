# Research: sources/newlib-cygwin/libgloss/mips/rules/mipshal.mk

## Purpose
Provides a reusable Makefile fragment for building applications against the MIPS HAL toolchain, linker scripts, endian flags, and post-processing rules.

## Important APIs/Data Structures
Key variables are `ABI`, `ENDIAN`, `ROMABLE`, `ELF_ENTRY`, `MIPS_ELF_ROOT`, `MIPS_TOOLCHAIN`, `CROSS_COMPILE`, `LDSCRIPT*`, `MIPS_HAL_LDFLAGS`, `CC`, `LD`, `OBJDUMP`, `OBJCOPY`, `READELF`, `NM`, and `STRIP`. Pattern rules build `%.rec` from `%.elf` and `%.hex` from `%.rec`.

## Control Flow
The make logic lowercases linker-symbol override names, turns selected variables into `--defsym __name=value`, selects linker scripts/toolchain prefix from `ABI`, validates `ENDIAN`, adds ROM and entry flags, requires `MIPS_ELF_ROOT`, then defines tools and pattern rules.

## Dependencies
Depends on GNU make functions, a MIPS ELF toolchain under `MIPS_ELF_ROOT`, linker scripts such as `uhi32.ld`, and `srec2hex.pl`.

## Integration Points
Included by top-level application Makefiles that want MIPS HAL defaults without duplicating toolchain setup.

## Risks
Environment variables can accidentally override inspected names. The `%.hex` rule always invokes `srec2hex.pl -EL`, even when `ENDIAN=EB`, which should be reviewed for big-endian builds.

## Test/Build Signals
Run make dry-runs for `ABI=32`, `ABI=64`, and `ABI=n32`, both endian modes, and ROM/non-ROM builds. Confirm generated linker flags and tool paths.
