# Research: sources/musl/arch/mips/bits/hwcap.h

## Purpose
This 14-line musl header for the `mips` port, declares hardware capability bit names exposed through auxiliary vector handling for CPU feature selection. It belongs to the aux vector and CPU-feature probing surface and is consumed through musl's architecture-first include search.

## Important APIs/Data Structures
- No inline functions are declared in this file.
- `HWCAP_MIPS_R6`
- `HWCAP_MIPS_MSA`
- `HWCAP_MIPS_CRC32`
- `HWCAP_MIPS_MIPS16`
- `HWCAP_MIPS_MDMX`
- `HWCAP_MIPS_MIPS3D`
- `HWCAP_MIPS_SMARTMIPS`
- `HWCAP_MIPS_DSP`
- `HWCAP_MIPS_DSP2`
- `HWCAP_MIPS_DSP3`
- `HWCAP_MIPS_MIPS16E2`
- `HWCAP_LOONGSON_MMI`
- `HWCAP_LOONGSON_EXT`
- `HWCAP_LOONGSON_EXT2`
- No named structs or typedefs are declared in this file.

Key extracted surface: macros/constants: `HWCAP_MIPS_R6`, `HWCAP_MIPS_MSA`, `HWCAP_MIPS_CRC32`, `HWCAP_MIPS_MIPS16`, `HWCAP_MIPS_MDMX`, `HWCAP_MIPS_MIPS3D`, `HWCAP_MIPS_SMARTMIPS`, `HWCAP_MIPS_DSP`, `HWCAP_MIPS_DSP2`, `HWCAP_MIPS_DSP3`, `HWCAP_MIPS_MIPS16E2`, `HWCAP_LOONGSON_MMI`, `HWCAP_LOONGSON_EXT`, `HWCAP_LOONGSON_EXT2`.

## Control Flow
There is no standalone runtime control flow; the file participates in compile-time ABI selection and lets higher-level libc functions use the correct numeric constants or structure layouts.

## Dependencies
Selected by the musl Makefile/include path through `-I$(srcdir)/arch/mips` before `arch/generic`, so it overrides generic fallbacks with target ABI values.

## Integration Points
This file integrates with getauxval(AT_HWCAP) users and optimized routines. In the build it is reached from the active architecture include directory and may shadow `arch/generic` definitions. Public headers under `include/` or internal files under `src/internal` consume the resulting constants, types, and helpers without needing to know which architecture supplied them.

## Risks
Incorrect numeric constants silently misroute syscalls, ioctl/fcntl flags, signal masks, or feature tests.

## Test/Build Signals
Build signal: compile musl for the selected ARCH and ensure public headers including this file compile with `-nostdinc` include ordering. Regression signal: compare generated headers and ABI constants against kernel UAPI expectations for this architecture.
