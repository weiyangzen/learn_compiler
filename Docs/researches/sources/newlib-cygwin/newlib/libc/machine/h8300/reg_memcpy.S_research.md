# Research: sources/newlib-cygwin/newlib/libc/machine/h8300/reg_memcpy.S

## Purpose
Provides a register-argument H8 helper `___reg_memcpy` that copies bytes backward.

## Important APIs/Data Structures
Exports `___reg_memcpy`. Inputs are destination in `A0`, source in `A1`, length in `A2`; result returns original destination in `A0`.

## Control Flow
The function saves the destination in `A3`, advances source and destination to their ends, then decrements and copies one byte at a time until reaching the original destination.

## Dependencies
Depends on `setarch.h`, `defines.h`, and the register-argument convention expected by compiler/runtime helper calls.

## Integration Points
Used as an internal helper distinct from public `_memcpy`, likely for compiler-generated calls with register arguments.

## Risks
Risks include overlap semantics being backward-copy only, pointer-width macro correctness, and exact register calling convention expectations.

## Test/Build Signals
Build H8 variants and test helper calls if compiler emits `___reg_memcpy`; otherwise compare direct assembly invocation against byte-copy reference.
