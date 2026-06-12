# Research: sources/musl/arch/sh/atomic_arch.h

## Purpose
This sh header supplies musl's architecture-specific atomic operations, memory barriers, and small low-level helpers used by generic synchronization code. It maps generic atomic hooks such as `a_ll`, `a_sc`, `a_barrier`, `a_pre_llsc`, `a_post_llsc`, `a_cas` to inline assembly suitable for the target ISA.

## Important APIs/Data Structures
- Includes: `libc.h`.
- Macros/constants: `a_ll`, `a_sc`, `a_barrier`, `a_pre_llsc`, `a_post_llsc`, `a_cas`.
- Functions or prototypes: `a_ll`, `__volatile__`, `a_sc`, `a_barrier`, `a_cas`, `__asm__`.
- Assembly symbol aliases: `r1`, `r2`, `r3`.

## Control Flow
- Generic atomic loops call the inline load-linked/store-conditional or compare/exchange hooks supplied here.
- Barrier helpers serialize memory according to the architecture requirements before or after LL/SC sequences.
- Crash and bit-scan helpers are single-purpose inline operations used by generic diagnostics or lock-free algorithms.

## Dependencies
- Direct include dependencies are `libc.h`.
- It depends on the sh compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `sh` builds; generic libc code includes this path through arch-specific include search order.
- Generic atomic and pthread synchronization code expects these hooks to match names declared in `atomic.h` conventions.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Inline assembly constraints are fragile across compiler versions and optimization levels; clobber lists and memory barriers must stay exact.

## Additional Notes
- The local scan found 6 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `a_ll`, `__volatile__`, `a_sc`, `a_barrier`, `a_cas`, `__asm__`, which are the main review anchors.
- Assembly-facing tokens include `r1`, `r2`, `r3`, `static`, `int`, `return`, `extern`, `register`.

## Test/Build Signals
- Build signal: compile musl for `sh` and ensure headers assemble under the supported compiler modes.
- Runtime signal: pthread, futex, and lock-free atomic stress tests are the relevant validation path.
