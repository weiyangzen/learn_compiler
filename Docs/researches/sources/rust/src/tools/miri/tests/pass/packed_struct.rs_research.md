# Research: sources/rust/src/tools/miri/tests/pass/packed_struct.rs

## Purpose
Exercises packed layout and unaligned field handling under Miri. The source is 151 line(s) long and contains 14 assertion site(s), 2 unsafe marker(s), 2 loop keyword occurrence(s), and 0 match expression(s).

## Important APIs/Data Structures
The declared local surface is functions: `test_basic`, `test_unsizing`, `test_drop`, `test_inner_packed`, `test_static`, `test_derive`, `main`. The notable runtime/API surface is raw pointer helpers; raw address-of macro; packed representation. Important call sites or helper names include `feature`, `test_basic`, `repr`, `allow`, `test`, `addr_of`, `read_unaligned`, `test_unsizing`, `test_drop`, `Wrap`, `drop`, `an`, `test_inner_packed`, `derive`, `Inner`, `Outer`, `clone`, `test_static`, and 7 more; these are the names a maintainer would inspect first when the test fails.

## Control Flow
Execution is organized around `main`. 14 assertion site(s) encode the expected result; 2 unsafe marker(s) isolate operations that Miri must validate; 2 loop keyword occurrence(s) drive repeated interpreter steps. The structure is intentionally small: the test runner only needs a successful compile and interpreted execution, while the assertions and unsafe blocks encode the semantic contract.

## Dependencies
imported modules: `std::collections::hash_map::DefaultHasher`, `std::hash::Hash`, `std::ptr`. attributes: `feature(unsize, coerce_unsized)`, `repr(packed)`, `allow(dead_code)`, `repr(packed, C)`, `derive(Clone, Copy)`, `derive(Copy, Clone, PartialEq, Eq, PartialOrd, Ord, Hash, Default, Debug)`. runtime/library surface: standard library. These dependencies matter because Miri pass tests are compiled by rustc/compiletest and then interpreted, so feature gates, target filters, and library shims are part of the test contract rather than incidental setup.

## Integration Points
The file belongs to the Miri general pass suite, so its integration point is the compiletest/Miri runner that builds this Rust source and interprets it. The generated research report for this file should therefore be read as coverage for that runner-facing behavior, not as an independent library module.

## Risks
unsafe operations make the expected result sensitive to aliasing, alignment, initialization, and pointer-provenance rules; packed fields must not accidentally be converted into unaligned references; pointer behavior is sensitive to strict-provenance and exposed-address semantics. The practical maintenance risk is false confidence: if assertions are weakened or directives drift, the test may still pass while no longer covering the original Miri behavior.

## Test/Build Signals
all runtime assertions pass under Miri; Miri reports no undefined-behavior diagnostic for the unsafe sections. A useful local signal is that this single source remains runnable through the Miri pass-test harness with its header directives preserved; no checklist state is encoded in this report.
