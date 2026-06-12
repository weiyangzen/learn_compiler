# Research: sources/newlib-cygwin/newlib/libc/machine/riscv/strcmp.S

## Purpose
Implements optimized RISC-V `strcmp`.

## Important APIs/Data Structures
Exports `strcmp`. Uses `SZREG`, optional Zbb `orc.b`/`ctz`/`clz`, null-detection masks, and macros for unrolled word checks and null-found cases.

## Control Flow
Size mode compares bytewise. Speed mode first requires compatible alignment, compares multiple words per loop, detects null bytes and mismatches, computes the first differing byte with endian-aware logic, and falls back to bytewise comparison for misaligned inputs.

## Dependencies
Includes `sys/asm.h` and `newlib.h`; depends on `__riscv_xlen`, Zbb, endian, hardware-misalignment, and code-model macros.

## Integration Points
Overrides libc `strcmp` for RISC-V.

## Risks
Risks are endian-specific first-difference selection, null-byte handling when words differ, and large-code-model mask placement.

## Test/Build Signals
Tests should cover equal strings, prefix relationships, mismatches at every byte offset, high-bit characters, misaligned addresses, RV32/RV64, and Zbb/non-Zbb.
