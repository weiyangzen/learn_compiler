# Research: sources/rust/tests/ui/track-diagnostics/track3.rs

## Purpose
This source is a negative diagnostic coverage case for diagnostic tracking, centered on `track3` and the UI harness checks for tracked diagnostics and annotations.

## Important APIs/Data Structures
- declared items include `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: -Z track-diagnostics`; `normalize-stderr: ".rs:\d+:\d+" -> ".rs:LL:CC"`; `normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> ""`.

## Integration Points
- This report should be read as a leaf UI test tied to the UI harness checks for tracked diagnostics and annotations. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `compile-flags: -Z track-diagnostics`; `dont-require-annotations: NOTE`; `normalize-stderr: ".rs:\d+:\d+" -> ".rs:LL:CC"`; `normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> ""`.
- expected diagnostics: ERROR=2, NOTE=2.
- diagnostic examples: `ERROR: cannot find struct, variant or union type `Blah` in this scope`; `NOTE: created at`; `ERROR: expected value, found builtin type `u8``; `NOTE: created at`.
- Source size: 15 line(s); this report was generated from the listed source file only.
