# Research: sources/rust/src/tools/clippy/tests/ui/filter_map_bool_then_unfixable.rs

## Purpose
This Clippy UI test fixture targets question mark, `filter_map` with `bool::then`. It encodes positive and negative examples as compiletest diagnostics so lint changes can be compared against expected output.

## Important APIs/Data Structures
functions: `issue11617`, `do_something`, `option_with_early_return`, `nested_type_with_early_return`. enums: `Foo`. derives under test: `Copy`, `Clone`.

## Control Flow
Helper/test functions such as `issue11617`, `do_something`, `option_with_early_return`, `nested_type_with_early_return` isolate individual trigger shapes. Modules `issue14368` group related examples and keep similarly named items from colliding. Branching constructs provide type/context variation and ensure diagnostics are attached to the intended expression arms.

## Dependencies
None visible in the fixture. Lints explicitly involved include `question_mark`, `filter_map_bool_then`.

## Integration Points
Lint configuration is declared through `allow(clippy::question_mark)`, `warn(clippy::filter_map_bool_then)`. Expected diagnostics are embedded with compiletest `//~` annotations (5 marker lines). It integrates with Clippy through the UI test harness, where the Rust source plus expected stderr/output files define the contract for lint behavior.

## Risks
Rustfix applicability is intentionally constrained; changing suggestions can invalidate the fixture even when lint detection still works.

## Test/Build Signals
The strongest build signal is the presence of 5 expected diagnostic marker lines.

## Source Notes
The fixture has 62 source lines and 1605 bytes. The report was derived only from the listed source file, treating compiletest comments and crate attributes as part of the source contract.
