# Research: sources/rust/src/tools/clippy/tests/ui/eager_transmute.rs

## Purpose
This Clippy UI test fixture targets transmute performed before it is needed, transmute int to non zero, missing transmute annotations. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `int_to_opcode`, `f`, `f2`, `get`, `eq`, `partial_cmp`, `niche_tests`, `main`. structs: `Data`, `NonMaxU8`, `NonZeroNonMaxU8`. enums: `Opcode`. impls: `$t`, `PartialEq<u8> for $t`, `PartialOrd<u8> for $t`. macros: `impls`.

## Control Flow
`main` is the primary execution/compilation surface; it constructs small expressions that the lint pass visits during type checking and lint emission. Helper/test functions such as `int_to_opcode`, `f`, `f2`, `get`, `niche_tests` isolate individual trigger shapes. Macro expansion is part of the flow; the fixture distinguishes spans originating in the test file from spans supplied by helper macros. Loop constructs are present to expose iterator, counter, or empty-loop behavior to the lint pass.

## Dependencies
`feature(rustc_attrs)`, `feature(pattern_types)`, `feature(pattern_type_macro)`, `use std::num::NonZero`, `use std::pat::pattern_type`. Lints explicitly involved include `eager_transmute`, `transmute_int_to_non_zero`, `missing_transmute_annotations`.

## Integration Points
Lint configuration is declared through `warn(clippy::eager_transmute)`, `allow(clippy::transmute_int_to_non_zero, clippy::missing_transmute_annotations)`. Expected diagnostics are embedded with compiletest `//~` annotations (17 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Macro hygiene and expansion spans can move diagnostics or suppress suggestions if the lint starts treating generated code differently. Nightly feature gates make the fixture sensitive to Rust feature stabilization or syntax changes.

## Test/Build Signals
The strongest build signal is the presence of 17 expected diagnostic marker lines.

## Source Notes
The fixture has 127 source lines and 4801 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
