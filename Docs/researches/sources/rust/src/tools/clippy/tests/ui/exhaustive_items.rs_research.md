# Research: sources/rust/src/tools/clippy/tests/ui/exhaustive_items.rs

## Purpose
This Clippy UI test fixture targets public exhaustive enums, public exhaustive structs. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. structs: `Exhaustive`, `NonExhaustive`, `ExhaustivePrivateFieldTuple`, `ExhaustivePrivateField`, `ExhaustivePrivate`, `NonExhaustivePrivate`, `A`. enums: `Exhaustive`, `ExhaustiveWithAttrs`, `NonExhaustive`, `ExhaustivePrivate`, `NonExhaustivePrivate`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Modules `enums`, `structs`, `issue14992` group related examples and keep similarly named items from colliding.

## Dependencies
`feature(default_field_values)`. Lints explicitly involved include `exhaustive_enums`, `exhaustive_structs`.

## Integration Points
Lint configuration is declared through `deny(clippy::exhaustive_enums, clippy::exhaustive_structs)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes. Documentation parsing depends on Markdown and rustdoc interpretation, so whitespace and link syntax are semantically important.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 96 source lines and 1693 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
