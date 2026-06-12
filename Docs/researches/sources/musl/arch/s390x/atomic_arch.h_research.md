# Research: sources/musl/arch/s390x/atomic_arch.h

## Purpose
This s390x header supplies musl's architecture-specific atomic operations, memory barriers, and small low-level helpers used by generic synchronization code. It maps generic atomic hooks such as `a_cas`, `a_cas_p`, `a_barrier`, `a_crash` to inline assembly suitable for the target ISA.

## Important APIs/Data Structures
- Macros/constants: `a_cas`, `a_cas_p`, `a_barrier`, `a_crash`.
- Functions or prototypes: `a_cas`, `__volatile__`, `a_barrier`, `a_crash`.

## Control Flow
- Generic atomic loops call the inline load-linked/store-conditional or compare/exchange hooks supplied here.
- Barrier helpers serialize memory according to the architecture requirements before or after LL/SC sequences.
- Crash and bit-scan helpers are single-purpose inline operations used by generic diagnostics or lock-free algorithms.

## Dependencies
- No direct `#include` dependencies are visible in this file.
- It depends on the s390x compiler backend accepting the inline assembly, register names, structure packing, and ABI constants used here.

## Integration Points
- Integrated by musl's architecture selection for `s390x` builds; generic libc code includes this path through arch-specific include search order.
- Generic atomic and pthread synchronization code expects these hooks to match names declared in `atomic.h` conventions.

## Risks
- ABI drift is the major risk: a wrong constant, register constraint, structure offset, or relocation value can compile cleanly but fail only on the target architecture.
- Inline assembly constraints are fragile across compiler versions and optimization levels; clobber lists and memory barriers must stay exact.

## Additional Notes
- The local scan found 4 distinct macro names; this is a strong indication the file is ABI/namespace sensitive.
- The local scan found callable/prototype names such as `a_cas`, `__volatile__`, `a_barrier`, `a_crash`, which are the main review anchors.
- Assembly-facing tokens include `static`, `return`.

## Test/Build Signals
- Build signal: compile musl for `s390x` and ensure headers assemble under the supported compiler modes.
- Runtime signal: pthread, futex, and lock-free atomic stress tests are the relevant validation path.
