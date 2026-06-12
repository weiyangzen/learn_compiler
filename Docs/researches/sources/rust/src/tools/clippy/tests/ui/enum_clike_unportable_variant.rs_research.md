# Research: sources/rust/src/tools/clippy/tests/ui/enum_clike_unportable_variant.rs

## Purpose
This Clippy UI test fixture targets C-like enum discriminants that are not portable across targets. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `main`. enums: `NonPortable`, `NonPortableNoHint`, `NonPortableSigned`, `NonPortableSignedNoHint`, `NonPortable2`. traits: `Trait`. impls: `Trait for usize`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
None visible in the fixture. Lints explicitly involved include `enum_clike_unportable_variant`.

## Integration Points
Compiletest directives: `//@ignore-bitwidth: 32`. Lint configuration is declared through `warn(clippy::enum_clike_unportable_variant)`. Expected diagnostics are embedded with compiletest `//~` annotations (9 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
The main risk is losing diagnostic coverage by simplifying examples, moving spans, or changing lint levels without updating expected UI output.

## Test/Build Signals
The strongest build signal is the presence of 9 expected diagnostic marker lines.

## Source Notes
The fixture has 59 source lines and 1153 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
