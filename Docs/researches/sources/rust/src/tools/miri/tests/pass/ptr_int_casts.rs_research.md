# Research: sources/rust/src/tools/miri/tests/pass/ptr_int_casts.rs

## Purpose
Exercises pointer arithmetic, casts, raw access, or provenance-sensitive behavior under Miri. The source is 75 line(s) long and contains 12 assertion site(s), 3 unsafe marker(s), 0 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `eq_ref`, `f`, `ptr_int_casts`, `ptr_int_ops`, `main`. The notable runtime/API surface is wrapping pointer offsets; raw pointer helpers; transmutation. Important call sites or helper names include `f`, `ptr_int_casts`, `wrapping_offset`, `null`, `eq_ref`, `transmute`, `x`, `ptr_int_ops`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 12 assertion site(s) encode the expected result; 3 unsafe marker(s) isolate operations that Miri must validate. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::{mem, ptr}`. no crate-level feature gate is visible in the file. test directives: `compile-flags: -Zmiri-permissive-provenance`, `revisions: stack tree tree_implicit_writes`, `[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `[tree]compile-flags: -Zmiri-tree-borrows`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; layout and initialization assumptions must continue to match Rust validity rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
