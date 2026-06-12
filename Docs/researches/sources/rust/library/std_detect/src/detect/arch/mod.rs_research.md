# Research: sources/rust/library/std_detect/src/detect/arch/mod.rs

## Purpose
This module wires all architecture-specific feature-declaration modules into the shared detection system and exports only the API appropriate for the active target.

## Important APIs/Data Structures
- It imports architecture modules with `#[macro_use]` so their generated macros are available.
- `cfg_select!` reexports the matching architecture module's public detection macro and internal items.
- For unsupported architectures it defines a fallback `Feature::Null` and empty `__is_feature_detected` module.

## Control Flow
Compile-time cfg selection chooses one architecture branch. Supported targets reexport the generated definitions from their `arch/*.rs` file; unsupported targets get a minimal fallback that makes the rest of the crate compile without usable feature detection.

## Dependencies
It depends on every listed architecture module and on `cfg_select!`. The generated exports are consumed by `detect/mod.rs` as `arch::__is_feature_detected` and `arch::Feature`.

## Integration Points
This is the central bridge between macro declarations and the public `std_detect` API. It decides which `is_*_feature_detected!` macro is in scope for a target.

## Risks
Incorrect cfgs can expose the wrong architecture API or hide a supported one. The fallback must remain consistent enough for generic code such as `features()` to compile on unsupported architectures.

## Test/Build Signals
Cross-target builds are the primary signal. Any unsupported target should still build with the fallback, while supported targets should export the correct macro and feature enum.
