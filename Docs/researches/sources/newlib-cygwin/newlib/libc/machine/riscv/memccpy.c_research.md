# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/memccpy.c

## Purpose
Provides the C-side selection for RISC-V `memccpy`.

## Important APIs/Data Structures
When size optimization is requested or vectors are unavailable, it includes the generic `../../string/memccpy.c`; otherwise the vector assembly file supplies the symbol.

## Control Flow
Preprocessor-only dispatch; no local runtime code in the vector-enabled fast configuration.

## Dependencies
Depends on `__OPTIMIZE_SIZE__`, `PREFER_SIZE_OVER_SPEED`, and `__riscv_vector`.

## Integration Points
Coordinates with `memccpy-asm.S` to avoid duplicate `memccpy` definitions.

## Risks
Risk is mismatched preprocessor conditions causing either no symbol or duplicate symbols.

## Test/Build Signals
Build both vector and non-vector configurations; link should resolve exactly one `memccpy`.
