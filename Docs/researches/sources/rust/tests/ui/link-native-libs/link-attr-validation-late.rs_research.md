# Research: sources/rust/tests/ui/link-native-libs/link-attr-validation-late.rs
## Purpose
This UI test verifies `#[link]` and native library attribute parsing, validation, propagation, target gating, and linker argument diagnostics. The file comment notes: Top-level ill-formed

## Important APIs/Data Structures
Top-level declarations include fn `main`. Native link attributes present: `link(name = "...", "literal")`, `link(name = "...", unknown)`, `link(name = "foo", name = "bar")`, `link(name = "...", kind = "dylib", kind = "bar")`, `link(name = "...", modifiers = "+verbatim", modifiers = "bar")`, `link(name = "...", cfg(false), cfg(false))`, `link(wasm_import_module = "foo", wasm_import_module = "bar")`, `link(name)`. Relevant crate/item attributes include `feature(link_cfg)`, `link(name = "...", cfg(false), cfg(false))`, `link(name = "...", cfg)`, `link(name = "...", cfg = "literal")`, `link(name = "...", cfg("literal"))`.

Key declared items:
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Attribute collection happens on extern blocks or items, then validation and native-library metadata emission decide whether diagnostics are produced.

## Dependencies
- `feature link_cfg`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute parsing, native library metadata, target cfg filtering, and linker command construction.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target-specific link kinds and framework support can require cfg filters to avoid false failures.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
