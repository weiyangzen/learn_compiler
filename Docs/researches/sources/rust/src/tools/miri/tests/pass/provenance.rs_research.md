# Research: sources/rust/src/tools/miri/tests/pass/provenance.rs

## Purpose
Exercises pointer arithmetic, casts, raw access, or provenance-sensitive behavior under Miri. The source is 134 line(s) long and contains 10 assertion site(s), 14 unsafe marker(s), 6 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`, `basic`, `bytewise_ptr_methods`, `bytewise_custom_memcpy`, `bytewise_custom_memcpy_chunked`, `int_load_strip_provenance`, `maybe_uninit_preserves_partial_provenance`. statics/constants: `PTR_SIZE`. The notable runtime/API surface is non-overlapping memory copies; non-overlapping swaps; raw pointer helpers; transmutation; explicit uninitialized memory. Important call sites or helper names include `basic`, `bytewise_ptr_methods`, `bytewise_custom_memcpy`, `bytewise_custom_memcpy_chunked`, `int_load_strip_provenance`, `maybe_uninit_preserves_partial_provenance`, `transmute`, `with_addr`, `swap_nonoverlapping`, `add`, `read`, `write`, `memcpy`, `push`, `as_mut_ptr`, `byte_add`, `write_unaligned`, `as_ptr`, and 2 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 10 assertion site(s) encode the expected result; 14 unsafe marker(s) isolate operations that Miri must validate; 6 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::{mem, ptr}`. no crate-level feature gate is visible in the file. test directives: `revisions: stack tree tree_implicit_writes`, `[tree_implicit_writes]compile-flags: -Zmiri-tree-borrows -Zmiri-tree-borrows-implicit-writes`, `[tree]compile-flags: -Zmiri-tree-borrows`. runtime/library surface: standard library; Miri-specific configuration. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. Header directives influence scheduling, target filtering, or command-line options for that runner. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; layout and initialization assumptions must continue to match Rust validity rules; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; compiletest honors the listed directives and flags; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
