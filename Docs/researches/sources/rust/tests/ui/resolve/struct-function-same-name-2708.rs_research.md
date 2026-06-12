# Research: sources/rust/tests/ui/resolve/struct-function-same-name-2708.rs

## Purpose
This positive/auxiliary UI test covers Rust name resolution for `struct function same name 2708`. It stresses item, module, macro, prelude, namespace, privacy, shadowing, and suggestion behavior during early compiler resolution.

## Important APIs/Data Structures
Important declarations/APIs visible in the file: struct `Font`, fn `drop`, fn `Font`, fn `main`. Main semantic features: associated types/projections, array repeat expressions, name resolution and imports. The source is small and purpose-built: 23 physical lines, 18 nonblank lines, 2 attribute/directive-style Rust attribute lines, and 0 inline diagnostic marker lines. Representative code fragments: `#![allow(dead_code)]`; `#![allow(non_snake_case)]`; `struct Font {`; `fontbuf: usize,`; `cairo_font: usize,`; `font_dtor: usize,`.

## Control Flow
The file uses `main` as the primary test entry point. One or more `impl` blocks connect declarations to methods, trait implementations, or inherent associated items. Key declarations are compiled together so their signatures and bodies create the expected constraints.

## Dependencies
Dependencies are intentionally minimal. The file uses only local declarations and the compiler/prelude context implied by the UI test harness.

## Integration Points
Integration point: this file lives under `sources/rust/tests/ui/resolve` and is consumed by Rust compiletest as a UI fixture. The report path mirrors the source path so downstream research indexes can connect diagnostics and compiler behavior back to `sources/rust/tests/ui/resolve/struct-function-same-name-2708.rs`.

## Risks
Risk lies in resolver namespace ordering, macro expansion interaction, import ambiguity, and suggestion quality; small resolver changes often affect both the primary error and help text. There are no inline expected-error annotations, so the main risk is unintended failure of a pass/build/auxiliary case.

## Test/Build Signals
Harness directives/attributes: @ run-pass; #![allow(dead_code)]; #![allow(non_snake_case)]. No `//~` diagnostic annotations appear, indicating a pass-style or auxiliary source unless external harness metadata says otherwise. Pass/build markers in the source are the strongest success signal.
