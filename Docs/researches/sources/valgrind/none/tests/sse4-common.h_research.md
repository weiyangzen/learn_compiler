# Research: sources/valgrind/none/tests/sse4-common.h

## Purpose
Provides shared x86/amd64 SSE4 test infrastructure: deterministic random data, vector formatting, MXCSR rounding control, masks for approximate results, and inline-assembly macros for exercising register and memory instruction forms.

## Important APIs/Data Structures
`V128`, `RRArgs`, `RMArgs`, `UInt`, `ULong`, `Bool`, `AllMask`, `ApproxPS`, `ApproxSS`, `randV128`, `showV128`, `get_mxcsr`, `set_mxcsr`, `set_sse_roundingmode`, and many `DO_*` inline-assembly macros are the important exported pieces.

## Control Flow
Consumers include the header, generate operands, invoke instruction macros that load XMM registers or memory operands, store results into temporary vectors, and print masked results for expected-output comparison.

## Dependencies
Depends on x86 or x86_64 inline assembly, SSE registers, MXCSR instructions, math builtins, `tests/malloc.h`, and libc formatting routines.

## Integration Points
This is a cross-test integration layer for SSE4 instruction fixtures in `none/tests/x86` and `none/tests/amd64` style directories.

## Risks
The macros are architecture-sensitive and register-allocation-sensitive. Strict-aliasing, MXCSR side effects, approximated floating-point results, and 32-bit vs 64-bit XMM register choices are the main risks.

## Test/Build Signals
It is not a standalone executable. Build success comes from downstream SSE4 tests compiling with the required CPU feature flags and producing stable vector-output fixtures.
