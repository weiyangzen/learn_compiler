# Research: sources/rust/src/tools/clippy/tests/ui/derived_hash_with_manual_eq.rs

## Purpose
This Clippy UI test fixture targets `PartialEq` derives that should also derive `Eq`, derived `Hash` paired with manual equality. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `eq`, `hash`, `main`. structs: `Foo`, `Bar`, `Baz`, `Bah`, `Span`. impls: `PartialEq<u64> for Foo`, `PartialEq for Bar`, `PartialEq<Baz> for Baz`, `std::hash::Hash for Bah`, `PartialEq for Span`. derives under test: `PartialEq`, `Hash`, `Debug`, `Clone`, `Copy`, `Eq`, `PartialOrd`, `Ord`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `hash` isolate individual trigger shapes. Modules `issue15708` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`standard library APIs`. Lints explicitly involved include `derive_partial_eq_without_eq`, `derived_hash_with_manual_eq`.

## Integration Points
Lint configuration is declared through `allow(clippy::derive_partial_eq_without_eq)`, `expect(clippy::derived_hash_with_manual_eq)`. Expected diagnostics are embedded with compiletest `//~` annotations (2 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 2 expected diagnostic marker lines.

## Source Notes
The fixture has 59 source lines and 1115 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
