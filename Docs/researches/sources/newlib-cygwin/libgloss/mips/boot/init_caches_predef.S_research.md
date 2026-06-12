# Research: sources/newlib-cygwin/libgloss/mips/boot/init_caches_predef.S

## Purpose
Predefined-constant variant of MIPS L1 cache initialization.

## Important APIs/Data Structures
Conditionally exports `__init_icache`, `__init_dcache`, and `__change_k0_cca` based on `predef.h` cache encodings such as `ILINE_ENC`, `DLINE_ENC`, `ILINE_SIZE`, `DLINE_SIZE`, `ITOTAL_BYTES`, and `DTOTAL_BYTES`.

## Control Flow
Uses compile-time cache geometry to issue multiple cache operations per loop iteration, clearing instruction and data cache tags. Enables KSEG0 cacheability when any L1 cache is present.

## Dependencies
Depends on `predef.h`, MIPS ISA revision for cache displacement limits, and MIPS cache instructions.

## Integration Points
Used in boot images where hardware cache geometry is generated ahead of time for smaller/faster boot code.

## Risks
Predefs must match the actual core; otherwise cache initialization can miss lines or touch invalid ranges. Release 6 displacement handling differs for 128-byte lines.

## Test/Build Signals
Build should include functions only for present caches; `corecheck_predef.S` can validate predefs before relying on them.
