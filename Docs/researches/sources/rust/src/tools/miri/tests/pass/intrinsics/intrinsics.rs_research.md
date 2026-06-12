# Research: sources/rust/src/tools/miri/tests/pass/intrinsics/intrinsics.rs

## Purpose
Exercises Rust compiler intrinsics and their Miri interpreter support in a pass-mode regression fixture. The source is 61 line(s) long and contains 14 assertion site(s), 2 unsafe marker(s), 2 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. structs: `Bomb`. impl blocks: `Drop for Bomb`. The notable runtime/API surface is unstable intrinsic imports. Important call sites or helper names include `feature`, `drop`, `size_of_val`, `size_of_val_raw`, `likely`, `unlikely`, `check_nondet`, `is_val_statically_known`, `forget`, `discriminant_value`, `Some`, `discriminant`, `let`, `ptr_metadata`, `size_of`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 14 assertion site(s) encode the expected result; 2 unsafe marker(s) isolate operations that Miri must validate; 2 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::intrinsics`, `std::mem::{discriminant, size_of, size_of_val, size_of_val_raw}`, `utils::check_nondet`. attributes: `feature(core_intrinsics, layout_for_ptr, ptr_metadata)`, `path = "../../utils/mod.rs"`. test directives: `compile-flags: -Zmiri-permissive-provenance`, `only the discriminant, nothing about the data.`. runtime/library surface: standard library; core library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri intrinsic pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. It connects rustc intrinsic lowering to the corresponding Miri intrinsic implementation. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
