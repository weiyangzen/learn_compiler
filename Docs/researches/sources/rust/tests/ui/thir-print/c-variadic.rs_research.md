# Research: sources/rust/tests/ui/thir-print/c-variadic.rs

## Purpose
This source is a successful type-check/build coverage case for THIR pretty-printing, centered on `c-variadic` and the rustc THIR construction and debug output path. It enables `c_variadic`.

## Important APIs/Data Structures
- declared items include `fn foo`.
- unstable features: `c_variadic`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point.

## Dependencies
- harness directives: `compile-flags: -Zunpretty=thir-tree --crate-type=lib`.
- feature gates: `c_variadic`.

## Integration Points
- This report should be read as a leaf UI test tied to the rustc THIR construction and debug output path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with rustc THIR lowering/pretty-print output; expression shape, pattern lowering, and const handling are the relevant boundaries.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `compile-flags: -Zunpretty=thir-tree --crate-type=lib`; `check-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 7 line(s); this report was generated from the listed source file only.
