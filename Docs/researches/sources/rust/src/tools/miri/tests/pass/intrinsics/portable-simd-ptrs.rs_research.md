# Research: sources/rust/src/tools/miri/tests/pass/intrinsics/portable-simd-ptrs.rs

## Purpose
Exercises Miri support for portable SIMD vectors that carry raw pointer lanes and therefore stress pointer provenance through vector operations. The source is 12 line(s) long and contains 0 assertion site(s), 0 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. The notable runtime/API surface is portable SIMD API; portable SIMD vector types; raw pointer helpers; exposed provenance APIs; reconstituted exposed provenance pointers. Important call sites or helper names include `feature`, `splat`, `null`, `cast`, `expose_provenance`, `with_exposed_provenance`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. successful completion is driven by straight-line evaluation and normal process exit. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::ptr`, `std::simd::prelude::*`. attributes: `feature(portable_simd)`. test directives: `compile-flags: -Zmiri-permissive-provenance`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri intrinsic pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It connects rustc intrinsic lowering to the corresponding Miri intrinsic implementation. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
SIMD behavior can vary with lane type, lane count, target-feature gates, and intrinsic lowering; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
the program compiles and exits successfully under Miri; compiletest honors the listed directives and flags. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
