# Research: sources/rust/library/std_detect/src/detect/macros.rs

## Purpose
This file defines the macro machinery that turns architecture feature lists into public `is_*_feature_detected!` macros, internal feature enums, string conversion, and per-feature detection functions.

## Important APIs/Data Structures
- `detect_feature!` checks compile-time `cfg(target_feature)` first unless `without cfg check: true` is specified, then calls the runtime detector.
- `check_cfg_feature!` validates target-feature cfg literals during compilation.
- `features!` is the main generator macro, consuming architecture metadata, aliases, no-runtime-detection literals, and feature declarations.

## Control Flow
`features!` expands into two public macros: one active on the target cfg and one that emits compile errors off-target. It also emits a `Feature` enum, `to_str`, optional `from_str`, and a `__is_feature_detected` module with one function per feature.

## Dependencies
The generated code calls `$crate::detect::check_for` and `$crate::detect_feature!`. It relies on architecture modules to provide well-formed feature names and stability attributes.

## Integration Points
Every `detect/arch/*.rs` file uses `features!`. The generated `Feature` enum is used by OS backends and cache initialization, while the generated public macro is the user-facing API.

## Risks
Macro changes affect all architectures. Public compile errors, aliases, stability attributes, and target cfg checks must remain precise. The generated enum ordering is a cache ABI within the crate.

## Test/Build Signals
Cross-target compilation validates both target and off-target macro branches. The `#[deny(unexpected_cfgs)]` block catches invalid `target_feature` names during build.
