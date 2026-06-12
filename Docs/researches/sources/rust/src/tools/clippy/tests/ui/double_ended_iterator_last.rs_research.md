# Research: sources/rust/src/tools/clippy/tests/ui/double_ended_iterator_last.rs

## Purpose
This Clippy UI test fixture targets `last` calls on double-ended iterators. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `last_arg`, `main`, `next`, `next_back`, `last`, `issue_14139`, `drop_order`, `drop`, `issue_14444`. structs: `DeIterator`, `SimpleIterator`, `CustomLast`, `DropDeIterator`, `S`. impls: `Iterator for DeIterator`, `DoubleEndedIterator for DeIterator`, `Iterator for SimpleIterator`, `Iterator for CustomLast`, `DoubleEndedIterator for CustomLast`, `Iterator for DropDeIterator`, `DoubleEndedIterator for DropDeIterator`, `std::ops::Drop for S`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `last_arg`, `next`, `next_back`, `last`, `issue_14139`, `drop_order`, `drop`, `issue_14444` isolate individual trigger shapes. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`standard library APIs`. Lints explicitly involved include `double_ended_iterator_last`.

## Integration Points
Lint configuration is declared through `warn(clippy::double_ended_iterator_last)`. Expected diagnostics are embedded with compiletest `//~` annotations (4 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 4 expected diagnostic marker lines. Explicit compiletest severity markers appear 2 times.

## Source Notes
The fixture has 134 source lines and 3926 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
