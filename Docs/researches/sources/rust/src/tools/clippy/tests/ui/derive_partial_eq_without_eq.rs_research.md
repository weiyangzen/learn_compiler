# Research: sources/rust/src/tools/clippy/tests/ui/derive_partial_eq_without_eq.rs

## Purpose
This Clippy UI test fixture targets `PartialEq` derives that should also derive `Eq`. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `eq`, `_from_mod`, `main`. structs: `NotPartialEq`, `MissingEq`, `AllowedMissingEq`, `ExpectedMissingEq`, `NotMissingEq`, `ManualEqImpl`, `CannotBeEq`, `ManualPartialEqImpl`, `GenericNotEq`, `GenericEq`, and 15 more. enums: `Enum`, `GenericEnum`, `EnumNotEq`, `MissingEqNonExhaustive2`, `MissingEqNonExhaustive3`. traits: `Group`, `Suite`. impls: `Eq for ManualEqImpl`, `PartialEq for ManualPartialEqImpl`. derives under test: `Debug`, `PartialEq`, `Eq`, `Clone`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `_from_mod` isolate individual trigger shapes. Modules `_hidden`, `struct_gen` group related examples and keep similarly named items from colliding. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
`core APIs`. Lints explicitly involved include `derive_partial_eq_without_eq`.

## Integration Points
Lint configuration is declared through `warn(clippy::derive_partial_eq_without_eq)`, `allow(clippy::derive_partial_eq_without_eq)`, `expect(clippy::derive_partial_eq_without_eq)`. Expected diagnostics are embedded with compiletest `//~` annotations (13 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works. Floating-point examples are sensitive to type inference, literal suffixes, and target-specific formatting of diagnostics.

## Test/Build Signals
The strongest build signal is the presence of 13 expected diagnostic marker lines.

## Source Notes
The fixture has 211 source lines and 4250 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
