# Research: sources/rust/library/std_detect/src/detect/cache.rs

## Purpose
This module caches runtime CPU feature detection so expensive OS/CPU probing runs once and later feature checks are cheap atomic bit tests.

## Important APIs/Data Structures
- `Initializer(u128)` is a mutable bitset used by OS backends to set/unset detected `Feature` bits.
- `CACHE: [Cache; 3]` stores initialized feature bits in up to three `AtomicUsize` slots.
- `Cache::INITIALIZED_BIT` distinguishes an initialized empty cache from an uninitialized cache.
- Optional `std_detect_env_override` support reads `RUST_STD_DETECT_UNSTABLE` and disables named features.

## Control Flow
`test(bit)` maps an absolute feature bit to a relative bit and cache slot. On a cache hit it returns the stored value. On a miss it calls cold `detect_and_initialize`, which invokes `os::detect_features`, optionally applies env overrides, initializes all cache slots, and returns the initializer for the immediate query.

## Dependencies
It depends on `core::sync::atomic`, generated `Feature::from_str` when env override is enabled, platform environment APIs, and `super::os::detect_features`.

## Integration Points
All generated `__is_feature_detected::*` functions flow through `detect::check_for` into `cache::test`. OS-specific detection modules return `cache::Initializer` values that this module commits globally.

## Risks
`CACHE_CAPACITY` must exceed the number of generated feature variants. Atomic ordering is relaxed by design because only per-location modification order is needed; changing this logic requires care. Environment overrides only disable, not enable, features.

## Test/Build Signals
Indirect tests come from all feature-detection callers. Builds with and without `std_detect_env_override` should compile. Debug assertions catch too many features or invalid slot values.
