# Research: sources/uclibc-ng/libc/string/csky/cskyv2/macro.S

## Purpose
This file provides the `csky assembly implementation for macro. In libc terms`, `macro` is a low-level string or memory primitive; the assembly exists to satisfy the standard ABI with target-specific register use and faster alignment-sensitive loops.

## Important APIs/Data Structures
- The file has no C-level functions; its API surface is the assembled labels or macro definitions consumed by neighboring sources.
- Primary contract: `macro` must preserve the corresponding libc ABI and observable behavior.

## Control Flow
- The control flow is a compact libc primitive loop with setup, repeated byte/word operations, and an exit path that returns the API-mandated value. The assembly exposes labels such as local loop labels and uses branches/predication rather than C helper calls for the hot path.

## Dependencies
- No external includes are present in this source; dependencies are the target assembler ABI and the parent build selecting this file.

## Integration Points
- Overrides or augments the generic implementation when uClibc-ng is configured for `csky`.

## Risks
- Assembly is sensitive to ABI register preservation, branch mode, alignment faults, and hidden-symbol annotation.
- Conditional ISA/ABI selection can produce correct code for one subtarget and broken code for another if guards drift.

## Test/Build Signals
- Source size signal: `20` lines in the listed source file.
- Build signal is successful assembly for the `csky` target plus exported/hidden symbol resolution for the local entry labels. Runtime confidence comes from libc string conformance tests that stress zero length, alignment, NUL termination, and overlap where the API promises it.
