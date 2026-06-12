# Research: sources/rust/tests/ui/link-native-libs/uikit-framework.rs
## Purpose
This UI test verifies `#[link]` and native library attribute parsing, validation, propagation, target gating, and linker argument diagnostics. The file comment notes: ! Check that linking to UIKit on platforms where that is available works.

## Important APIs/Data Structures
Top-level declarations include fn `UIApplicationMain`, fn `main`. Native link attributes present: `link(name = "UIKit", kind = "framework")`.

Key declared items:
- `fn UIApplicationMain`
- `fn main`

## Control Flow
The file is driven by free functions and item signatures; the UI harness compiles those items even when no runtime entry point is central. Attribute collection happens on extern blocks or items, then validation and native-library metadata emission decide whether diagnostics are produced.

## Dependencies
- `use std::ffi::{c_char, c_int, c_void}`
- `core::ptr`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to attribute parsing, native library metadata, target cfg filtering, and linker command construction.

## Risks
- target-specific link kinds and framework support can require cfg filters to avoid false failures.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
