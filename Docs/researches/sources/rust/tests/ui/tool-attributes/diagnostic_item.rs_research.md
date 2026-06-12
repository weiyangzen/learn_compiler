# Research: sources/rust/tests/ui/tool-attributes/diagnostic_item.rs

## Purpose
This source is a negative diagnostic coverage case for tool attributes and tool lints, centered on `diagnostic-item` and registered tool namespaces, diagnostic attributes, and lint routing.

## Important APIs/Data Structures
- declared items include `struct Foomp`, `fn main`.
- notable attributes: `#[rustc_diagnostic_item]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 1 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to registered tool namespaces, diagnostic attributes, and lint routing. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with attribute validation and lint namespace resolution for tool-qualified attributes.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=1, NOTE=1.
- diagnostic examples: `ERROR: use of an internal attribute [E0658]`; `NOTE: the `#[rustc_diagnostic_item]` attribute allows the compiler to reference types from the standard li`.
- Source size: 5 line(s); this report was generated from the listed source file only.
