# Research: sources/rust/tests/ui/track-diagnostics/track.rs

## Purpose
This source is a negative diagnostic coverage case for diagnostic tracking, centered on `track` and the UI harness checks for tracked diagnostics and annotations.

## Important APIs/Data Structures
- declared items include `fn main`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 3 compiler error site(s).

## Dependencies
- harness directives: `compile-flags: -Z track-diagnostics`; `normalize-stderr: ".rs:\d+:\d+" -> ".rs:LL:CC"`; `normalize-stderr: "note: rustc .+ running on .+" -> "note: rustc $$VERSION running on $$TARGET"`; `normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> ""`; `normalize-stderr: "note: compiler flags: .*-Z ui-testing.*-Z track-diagnostics" -> "note: compiler flags: ... -Z ui-testing ... -Z track-diagnostics"`.

## Integration Points
- This report should be read as a leaf UI test tied to the UI harness checks for tracked diagnostics and annotations. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `compile-flags: -Z track-diagnostics`; `dont-require-annotations: NOTE`; `rustc-env:RUST_BACKTRACE=0`; `failure-status: 101`; `normalize-stderr: ".rs:\d+:\d+" -> ".rs:LL:CC"`; `normalize-stderr: "note: rustc .+ running on .+" -> "note: rustc $$VERSION running on $$TARGET"`; `normalize-stderr: "/rustc(?:-dev)?/[a-z0-9.]+/" -> ""`; `normalize-stderr: "note: compiler flags: .*-Z ui-testing.*-Z track-diagnostics" -> "note: compiler flags: ... -Z ui-testing ... -Z track-diagnostics"`.
- expected diagnostics: ERROR=3, NOTE=3.
- diagnostic examples: `ERROR: cannot find value `rust` in this scope`; `NOTE: created at`; `ERROR: `break` outside of a loop or labeled block`; `NOTE: created at`; `ERROR: It looks like you're trying to break rust; would you like some ICE?`.
- Source size: 25 line(s); this report was generated from the listed source file only.
