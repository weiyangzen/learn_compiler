# Research: sources/rust/tests/ui/tool-attributes/multiple-registered.rs

## Purpose
This source is a successful type-check/build coverage case for tool attributes and tool lints, centered on `multiple-registered` and registered tool namespaces, diagnostic attributes, and lint routing. It enables `register_tool`.

## Important APIs/Data Structures
- declared items include `fn main`.
- unstable features: `register_tool`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic.

## Dependencies
- feature gates: `register_tool`.

## Integration Points
- This report should be read as a leaf UI test tied to registered tool namespaces, diagnostic attributes, and lint routing. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration is with attribute validation and lint namespace resolution for tool-qualified attributes.

## Risks
- unstable feature gates and `-Z` flags are sensitive to compiler-internal renames or solver changes.

## Test/Build Signals
- UI directives/signals: `check-pass`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 7 line(s); this report was generated from the listed source file only.
