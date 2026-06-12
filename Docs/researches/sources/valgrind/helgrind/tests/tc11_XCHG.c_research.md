# Research: sources/valgrind/helgrind/tests/tc11_XCHG.c

## Purpose
This positive atomic test verifies Helgrind recognizes exchange operations as atomic synchronization, including x86 `xchg` with implicit or redundant lock semantics and equivalent platform fallbacks.

## Important APIs/Data Structures
Global `int x` is exchanged by parent and child through `XCHG_M_R` and `XCHG_M_R_with_redundant_LOCK` macros. The macros are implemented with inline assembly or compiler compare-and-swap depending on platform.

## Control Flow
The child exchanges `12345` with `x`; the parent exchanges `6789` with `x`; both assert that the observed old value is one of the expected interleavings. The parent joins and prints `success` if its exchange result is valid.

## Dependencies
It depends on `config.h`, pthreads, assertions, platform macros, and compiler atomic builtins for non-native exchange fallbacks.

## Integration Points
It extends Helgrind hardware atomic recognition beyond increment loops and covers x86 implicit-lock `xchg`.

## Risks
The source has many platform branches and compile-time `#error` for unsupported architectures. Incorrect assembly can break either atomicity or register constraints.

## Test/Build Signals
Expected stdout is `success` and no race report on `x`.
