# Research: sources/rust/tests/ui/thir-print/str-patterns.rs

## Purpose
This source is a successful type-check/build coverage case for THIR pretty-printing, centered on `str-patterns` and the rustc THIR construction and debug output path.

## Important APIs/Data Structures
- declared items include `fn hello_world`, `const CONSTANT`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point const contexts or const trait syntax force evaluation/type-checking in const-sensitive phases.

## Dependencies
- harness directives: `edition: 2024`; `compile-flags: -Zunpretty=thir-flat`.

## Integration Points
- This report should be read as a leaf UI test tied to the rustc THIR construction and debug output path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with rustc THIR lowering/pretty-print output; expression shape, pattern lowering, and const handling are the relevant boundaries.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `edition: 2024`; `compile-flags: -Zunpretty=thir-flat`; `check-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 17 line(s); this report was generated from the listed source file only.
