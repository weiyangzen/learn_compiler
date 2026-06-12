# Research: sources/rust/tests/ui/link-native-libs/auxiliary/link-cfg-works-transitive-rlib.rs
## Purpose
This UI test verifies `#[link]` and native library attribute parsing, validation, propagation, target gating, and linker argument diagnostics. It is an auxiliary crate consumed by another UI test rather than a standalone top-level scenario.

## Important APIs/Data Structures
The file relies mostly on expressions, attributes, or malformed syntax rather than many named APIs. Native link attributes present: `link(name = "foo", cfg(foo))`. Relevant crate/item attributes include `feature(link_cfg)`, `crate_type = "rlib"`, `link(name = "foo", cfg(foo))`.

## Control Flow
The compiler harness processes item declarations directly; behavior is triggered during parsing, lowering, type checking, layout, or codegen as applicable. Attribute collection happens on extern blocks or items, then validation and native-library metadata emission decide whether diagnostics are produced.

## Dependencies
- `feature link_cfg`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Integrates with companion auxiliary crates through `aux-build`/`extern crate` metadata rather than Cargo package wiring. Connects to attribute parsing, native library metadata, target cfg filtering, and linker command construction.

## Risks
- uses unstable feature gates, so parser/type-system changes can alter both behavior and diagnostics.
- target-specific link kinds and framework support can require cfg filters to avoid false failures.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
