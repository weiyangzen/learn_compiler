# Research: sources/rust/tests/ui/tool-attributes/nested-disallowed.rs

## Purpose
This source is a negative diagnostic coverage case for tool attributes and tool lints, centered on `nested-disallowed` and registered tool namespaces, diagnostic attributes, and lint routing. It enables `register_tool`.

## Important APIs/Data Structures
- declared items include `fn main`.
- unstable features: `register_tool`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic expected-error annotations pin 1 compiler error site(s).

## Dependencies
- feature gates: `register_tool`.

## Integration Points
- This report should be read as a leaf UI test tied to registered tool namespaces, diagnostic attributes, and lint routing. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with attribute validation and lint namespace resolution for tool-qualified attributes.

## Risks
- diagnostic wording or span drift can break the UI annotations even when the compiler still rejects the code.
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: no explicit UI directive lines were present in the source.
- expected diagnostics: ERROR=1.
- diagnostic examples: `ERROR: malformed `register_tool` attribute input`.
- Source size: 4 line(s); this report was generated from the listed source file only.
