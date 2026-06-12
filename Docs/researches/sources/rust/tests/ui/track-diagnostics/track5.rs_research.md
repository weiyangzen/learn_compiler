# Research: sources/rust/tests/ui/track-diagnostics/track5.rs

## Purpose
This source is a negative diagnostic coverage case for diagnostic tracking, centered on `track5` and the UI harness checks for tracked diagnostics and annotations.

## Important APIs/Data Structures
- the file intentionally keeps APIs minimal, using small local items to isolate diagnostic tracking.

## Control Flow
- the UI harness compiles the item graph directly without depending on an application entry point expected-error annotations pin 1 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: -Z track-diagnostics`; `normalize-stderr: ".rs:\d+:\d+" -> ".rs:LL:CC"`; `normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> ""`.

## Integration Points
- This report should be read as a leaf UI test tied to the UI harness checks for tracked diagnostics and annotations. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `compile-flags: -Z track-diagnostics`; `dont-require-annotations: NOTE`; `normalize-stderr: ".rs:\d+:\d+" -> ".rs:LL:CC"`; `normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> ""`.
- expected diagnostics: ERROR=1, NOTE=1.
- diagnostic examples: `ERROR: unexpected closing delimiter: `}``; `NOTE: created at`.
- Source size: 11 line(s); this report was generated from the listed source file only.
