# Research: sources/rust/library/std_detect/src/detect/mod.rs

## Purpose
This is the top-level runtime feature detection module. It explains the architecture/OS split, imports macros and architecture declarations, chooses the OS backend, and exposes internal `check_for` plus an unstable feature iterator.

## Important APIs/Data Structures
- `pub use self::arch::__is_feature_detected` exposes internal functions needed by generated public macros.
- `pub(crate) use self::arch::Feature` makes generated feature variants available to OS modules.
- `fn check_for(x: Feature) -> bool` delegates to `cache::test`.
- `pub fn features()` iterates all generated features and returns `(name, enabled)` pairs on supported architectures.

## Control Flow
`cfg_select!` chooses an OS backend: Miri and unsupported targets use `os/other.rs`, x86 uses `os/x86.rs`, Linux/Android use `os/linux/mod.rs`, FreeBSD/OpenBSD use their OS modules, Windows AArch64 uses a Windows backend, and Apple AArch64 uses Darwin sysctl detection.

## Dependencies
It depends on `macros`, `arch`, `bit`, `cache`, and exactly one selected OS backend. The selected backend must provide `detect_features() -> cache::Initializer`.

## Integration Points
This module is the join point for generated architecture APIs and OS-specific hardware probing. Public macros expand through `__is_feature_detected` into `check_for`, then into the cache and OS backend.

## Risks
Backend selection cfgs are critical. Referenced modules not present for a target would fail compilation. The `features()` iterator uses `transmute` over enum discriminants, so the generated enum must remain dense from zero to `_last`.

## Test/Build Signals
Successful cross-target builds verify cfg selection. Runtime calls to public macros and `features()` validate the complete arch/cache/OS path.
