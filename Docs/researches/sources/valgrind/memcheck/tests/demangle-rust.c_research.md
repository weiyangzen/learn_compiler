# Research: sources/valgrind/memcheck/tests/demangle-rust.c

## Purpose

`sources/valgrind/memcheck/tests/demangle-rust.c` defines Rust-mangled C symbols to verify Rust demangling in reports. The source is 33 lines and is intentionally small or targeted so the expected Memcheck behavior is easy to isolate.

## Important APIs and Data Structures

includes #include <stdlib.h>; functions _RINvYNtNtCs4uGc65yWeeX_12rustc_middle2ty13PredicateKindNtNtB5_4fold12TypeFoldable9fold_withNtNtNtCsgI90OQiJWEs_11rustc_infer5infer7resolve24OpportunisticVarResolverECsdozMG8X9FIu_21rustc_trait_selection, _RNvNtNtCsaqSe1lZGvEL_12rustc_expand3mbe12macro_parser8parse_tt, _ZN4core3str5lossy9Utf8Lossy10from_bytes17heb1677c8cb728b0bE, main; notable calls/client APIs malloc, free. Source comments identify the intent as: Valgrind supports demangling Rust symbols (both the "v0" and "legacy" / mangling schemes), but we don't want to add a dependency on the Rust.

## Control Flow

Control flow starts at `main`, allocates memory and then inspects, frees, corrupts, or intentionally misuses it, and exits after the expected diagnostic or platform behavior has been produced.

## Dependencies

It depends on headers: #include <stdlib.h>.

## Integration Points

It integrates with Memcheck replacement allocators, syscall wrappers, client-request handling, stack unwinding, demangling, shadow-memory propagation, or platform filters according to the APIs it calls. The surrounding Valgrind test harness supplies compiler flags, runtime options, and expected-output comparison.

## Risks

Risks: allocator behavior and replacement-wrapper metadata must match the expected allocation family and block sizes.

## Test and Build Signals

Build/test signals are successful compilation under the Valgrind testsuite, execution under Memcheck with the intended `.vgtest` options when present, and stderr/stdout matching the corresponding expected output after any listed filters. Meaningful failures are missing diagnostics, extra false positives, crashes inside Valgrind, or platform-gated compile failures.
