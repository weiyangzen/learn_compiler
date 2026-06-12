# Research: sources/rust/tests/ui/test-attrs/test-runner-hides-buried-main.rs

## Purpose
This source is a runtime pass coverage case for test harness attributes, centered on `test-runner-hides-buried-main` and the libtest/custom-test-framework lowering path. It enables `rustc_attrs`.

## Important APIs/Data Structures
- declared items include `fn b`, `fn c`.
- unstable features: `rustc_attrs`.
- notable attributes: `#[rustc_main]`.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point.

## Dependencies
- harness directives: `compile-flags: --test`.
- feature gates: `rustc_attrs`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `run-pass`; `compile-flags: --test`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 15 line(s); this report was generated from the listed source file only.
