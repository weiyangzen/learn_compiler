# Research: sources/rust/tests/ui/link-native-libs/modifiers-bad.rs
## Purpose
This UI test verifies `#[link]` and native library attribute parsing, validation, propagation, target gating, and linker argument diagnostics. The file comment notes: Tests various illegal values for the "modifier" part of an `-l` flag. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `main`.

Key declared items:
- `fn main`

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. Attribute collection happens on extern blocks or items, then validation and native-library metadata emission decide whether diagnostics are produced. The source contains 4 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- No explicit `use`, `extern crate`, `aux-build`, or feature dependency was found in this source file.

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute parsing, native library metadata, target cfg filtering, and linker command construction.

## Risks
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target-specific link kinds and framework support can require cfg filters to avoid false failures.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 4 total; samples: `[blank]~? ERROR invalid linking modifier syntax, expected '+' or '-' prefix`; `[no-prefix]~? ERROR invalid linking modifier syntax, expected '+' or '-' prefix`; `[prefix-only]~? ERROR unknown linking modifier ```; `[unknown]~? ERROR unknown linking modifier `ferris``. The file uses Rust UI annotation comments, so span placement is part of the build signal.
