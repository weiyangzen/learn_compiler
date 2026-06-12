# Research: sources/rust/src/tools/miri/tests/pass/issues/issue-3200-packed2-field-offset.rs

## Purpose
Regression test for `issue-3200-packed2-field-offset`; it keeps the named Rust or Miri issue covered by a small program that must compile and execute successfully under Miri. The source is 40 line(s) long and contains 2 assertion site(s), 2 unsafe marker(s), 1 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `main`. structs: `Slice`, `PackedSized`, `PackedUnsized`. impl blocks: `PackedSized`. The notable runtime/API surface is raw pointer helpers; raw address-of macro; transmutation; packed representation. Important call sites or helper names include `feature`, `repr`, `packed`, `Slice`, `allow`, `unsize`, `transmute`, `size_of_val_raw`, `addr_of`, `read_unaligned`; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 2 assertion site(s) encode the expected result; 2 unsafe marker(s) isolate operations that Miri must validate; 1 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::mem`. attributes: `feature(layout_for_ptr)`, `repr(packed(4))`, `allow(dead_code)`, `repr(packed(2), C)`. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri issue-regression pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The filename ties the scenario to a previously reported regression, making future failures easy to route back to that issue family. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; layout and initialization assumptions must continue to match Rust validity rules; packed fields must not accidentally be converted into unaligned references; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
