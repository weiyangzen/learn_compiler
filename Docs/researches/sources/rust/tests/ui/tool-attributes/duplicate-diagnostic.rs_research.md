# Research: sources/rust/tests/ui/tool-attributes/duplicate-diagnostic.rs

## Purpose
This source is a negative diagnostic coverage case for tool attributes and tool lints, centered on `duplicate-diagnostic` and registered tool namespaces, diagnostic attributes, and lint routing. It enables `rustc_attrs`.

## Important APIs/Data Structures
- declared items include `struct Foo`, `fn main`.
- unstable features: `rustc_attrs`.
- imports/crates: `extern crate p1;`, `extern crate p2;`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 1 compiler error site(s).

## Dependencies
- harness directives: `aux-build: p1.rs`; `aux-build: p2.rs`.
- source imports/crates: `extern crate p1;`; `extern crate p2;`.
- feature gates: `rustc_attrs`.

## Integration Points
- This report should be read as a leaf UI test tied to registered tool namespaces, diagnostic attributes, and lint routing. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with attribute validation and lint namespace resolution for tool-qualified attributes.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- auxiliary crate build order and crate metadata must remain aligned with the main test.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `aux-build: p1.rs`; `aux-build: p2.rs`.
- expected diagnostics: ERROR=1, NOTE=1.
- diagnostic examples: `ERROR: duplicate diagnostic item in crate `duplicate_diagnostic`: `Foo``; `NOTE: the diagnostic item is first defined in crate `p2``.
- Source size: 14 line(s); this report was generated from the listed source file only.
