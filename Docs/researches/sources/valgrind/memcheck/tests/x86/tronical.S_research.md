# Research: sources/valgrind/memcheck/tests/x86/tronical.S

## Purpose
This assembly regression test ensures a bitfield-style `cmpb` followed by `js` no longer causes a false Memcheck error.

## Important APIs and Data Structures
It exports `set`, `get`, and `main`, uses global `foo`, allocates four bytes, sets the high bit with `orb $128`, then tests it with `cmpb $0` and `js`.

## Control Flow
`main` allocates storage for `foo`, calls `set`, calls `get`, and returns zero. `get` prints `blieb` only if the sign test does not take the expected branch.

## Dependencies
It depends on 32-bit x86 assembly, `printf`, `malloc`, and Valgrind symbol macros from `tests/asm.h`.

## Integration Points
The test is built as `tronical` with `@LDFLAG_NO_PIE@` and uses `filter_tronical` to normalize diagnostics if any. It guards x86 eflags dataflow modeling.

## Risks
The source is handwritten old-GCC-style assembly and platform symbol decoration can break portability. The expected behavior is mostly absence of false positives, which can be hard to distinguish from over-filtering.

## Test/Build Signals
Passing behavior is normal exit without the historic false undefined-value warning.
