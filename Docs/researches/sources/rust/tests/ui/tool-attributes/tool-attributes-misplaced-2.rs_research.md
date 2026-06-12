# Research: sources/rust/tests/ui/tool-attributes/tool-attributes-misplaced-2.rs

## Purpose
This source is a negative diagnostic coverage case for tool attributes and tool lints, centered on `tool-attributes-misplaced-2` and registered tool namespaces, diagnostic attributes, and lint routing.

## Important APIs/Data Structures
- declared items include `struct S`, `fn main`.
- notable attributes: `#[derive(rustfmt::skip)]`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 2 compiler error site(s).

## Dependencies
- no external crate dependency is declared in the source; it depends on the Rust UI harness and standard prelude/core language behavior.

## Integration Points
- This report should be read as a leaf UI test tied to registered tool namespaces, diagnostic attributes, and lint routing. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with attribute validation and lint namespace resolution for tool-qualified attributes.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=2.
- diagnostic examples: `ERROR: expected derive macro, found tool attribute `rustfmt::skip``; `ERROR: expected macro, found tool attribute `rustfmt::skip``.
- Source size: 6 line(s); this report was generated from the listed source file only.
