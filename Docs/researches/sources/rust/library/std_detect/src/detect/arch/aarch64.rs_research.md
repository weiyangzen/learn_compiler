# Research: sources/rust/library/std_detect/src/detect/arch/aarch64.rs

## Purpose
This architecture module declares runtime feature-detection support for AArch64. It feeds the shared `features!` macro with the target cfg, public macro name, supported string literals, stability attributes, aliases, and feature enum variants.

## Important APIs/Data Structures
- The public macro is `is_aarch64_feature_detected!`.
- The generated internal `Feature` enum gives each supported feature a bit index in the runtime cache.
- The supported feature set covers a large FEAT_* list including ASIMD/NEON, crypto, atomics, SVE/SME, FP8, MTE, pointer authentication, and version-only no-runtime-detection names.
- Some entries use `without cfg check: true`, aliases via `@BIND_FEATURE_NAME`, or `@NO_RUNTIME_DETECTION` for literals that cannot be probed at runtime.

## Control Flow
There is no ordinary Rust control flow in this file beyond macro input. At expansion time, `features!` creates the public detection macro, `Feature::to_str`, optional `Feature::from_str`, and per-feature functions under `__is_feature_detected` that call `detect::check_for`.

## Dependencies
The file depends on `features!`, `detect_feature!`, and `check_cfg_feature!` from `detect/macros.rs`, plus runtime cache and OS detection indirectly through `detect::check_for`.

## Integration Points
It is consumed by `detect/arch/mod.rs`, which exports this architecture's macro only on matching targets. OS backends set bits using the same generated `Feature` variants, so variant ordering must stay aligned with cache usage.

## Risks
Adding features can exceed `cache::CACHE_CAPACITY` if not kept in sync. Literal names, aliases, and stability attributes are public API, so changes can be breaking. Features marked without cfg checks rely entirely on runtime probing and must be intentional.

## Test/Build Signals
Compilation validates `target_feature` cfg names through the generated `#[deny(unexpected_cfgs)]` block. Runtime signals come from OS backend tests and macro users invoking `is_aarch64_feature_detected!` on supported targets.
