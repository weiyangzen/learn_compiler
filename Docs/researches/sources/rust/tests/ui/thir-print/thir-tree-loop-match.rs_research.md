# Research: sources/rust/tests/ui/thir-print/thir-tree-loop-match.rs

## Purpose
This source is a successful type-check/build coverage case for THIR pretty-printing, centered on `thir-tree-loop-match` and the rustc THIR construction and debug output path. It enables `loop_match`.

## Important APIs/Data Structures
- declared items include `fn boolean`, `fn main`.
- unstable features: `loop_match`.
- notable attributes: `#[loop_match]`, `#[const_continue]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic.

## Dependencies
- harness directives: `compile-flags: -Zunpretty=thir-tree`.
- feature gates: `loop_match`.

## Integration Points
- This report should be read as a leaf UI test tied to the rustc THIR construction and debug output path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with rustc THIR lowering/pretty-print output; expression shape, pattern lowering, and const handling are the relevant boundaries.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `check-pass`; `compile-flags: -Zunpretty=thir-tree`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 22 line(s); this report was generated from the listed source file only.
