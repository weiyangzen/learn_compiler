# Research: sources/rust/src/tools/clippy/tests/ui/field_scoped_visibility_modifiers.rs

## Purpose
This Clippy UI test fixture targets visibility modifiers on fields in contexts where they do not apply, needless pub self. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. structs: `MyStruct`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Modules `pub_module` group related examples and keep similarly named items from colliding.

## Dependencies
None visible in the fixture. Lints explicitly involved include `field_scoped_visibility_modifiers`, `needless_pub_self`.

## Integration Points
Lint configuration is declared through `warn(clippy::field_scoped_visibility_modifiers)`, `allow(clippy::needless_pub_self)`. Expected diagnostics are embedded with compiletest `//~` annotations (3 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 3 expected diagnostic marker lines.

## Source Notes
The fixture has 24 source lines and 744 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
