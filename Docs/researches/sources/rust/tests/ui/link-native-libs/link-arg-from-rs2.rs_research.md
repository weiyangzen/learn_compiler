# Research: sources/rust/tests/ui/link-native-libs/link-arg-from-rs2.rs
## Purpose
This UI test verifies `#[link]` and native library attribute parsing, validation, propagation, target gating, and linker argument diagnostics. It is expected to emit diagnostics annotated in the source.

## Important APIs/Data Structures
Top-level declarations include fn `main`. Native link attributes present: `link(kind = "link-arg", name = "arg", modifiers = "+export-symbols")`. Relevant crate/item attributes include `feature(link_arg_attribute)`.

Key declared items:
- `fn main`

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. Attribute collection happens on extern blocks or items, then validation and native-library metadata emission decide whether diagnostics are produced. The source contains 1 inline expected diagnostic marker(s), so the negative path is part of the intended control flow.

## Dependencies
- `feature link_arg_attribute`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute parsing, native library metadata, target cfg filtering, and linker command construction.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- diagnostic wording or span changes can break the UI expectation even when compiler behavior is still correct.
- target-specific link kinds and framework support can require cfg filters to avoid false failures.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. Inline diagnostic markers: 1 total; samples: `~^ ERROR linking modifier `export-symbols` is only compatible with `static` linking kind`. The file uses Rust UI annotation comments, so span placement is part of the build signal.
