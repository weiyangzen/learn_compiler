# Research: sources/rust/src/tools/clippy/tests/ui/enum_variants.rs

## Purpose
This Clippy UI test fixture targets enum variant names that repeat the enum name, upper case acronyms. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. structs: `FooError`, `BarError`, `BazError`. enums: `FakeCallType`, `FakeCallType2`, `Foo`, `Fooo`, `Food`, `Stuff`, `BadCallType`, `TwoCallType`, `Consts`, `Two`, and 23 more.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Modules `allowed`, `issue9018`, `allow_attributes_on_variants`, `issue11494`, `encapsulated`, `types` group related examples and keep similarly named items from colliding.

## Dependencies
None visible in the fixture. Lints explicitly involved include `enum_variant_names`, `upper_case_acronyms`.

## Integration Points
Lint configuration is declared through `warn(clippy::enum_variant_names)`, `allow(non_camel_case_types, clippy::upper_case_acronyms)`, `allow(clippy::enum_variant_names)`. Expected diagnostics are embedded with compiletest `//~` annotations (16 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 16 expected diagnostic marker lines.

## Source Notes
The fixture has 238 source lines and 3363 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
