# Research: sources/rust/tests/ui/link-native-libs/lib-defaults.rs
## Purpose
This UI test verifies `#[link]` and native library attribute parsing, validation, propagation, target gating, and linker argument diagnostics. The file comment notes: ! By default, `-l NAME` without an explicit kind will default to dylib. However, if there's also ! an `#[link(name = NAME, kind = KIND)]` attribute with an explicit `KIND`, it should override the ! CLI flag. In particula

## Important APIs/Data Structures
Top-level declarations include fn `rust_dbg_extern_identity_u32`, fn `main`. Native link attributes present: `link(name = NAME, kind = KIND)`, `link(name = "rust_test_helpers", kind = "static")`.

Key declared items:
- `fn rust_dbg_extern_identity_u32`
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Attribute collection happens on extern blocks or items, then validation and native-library metadata emission decide whether diagnostics are produced.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute parsing, native library metadata, target cfg filtering, and linker command construction.

## Risks
- target-specific link kinds and framework support can require cfg filters to avoid false failures.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
