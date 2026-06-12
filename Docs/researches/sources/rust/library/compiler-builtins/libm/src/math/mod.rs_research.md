# Research: sources/rust/library/compiler-builtins/libm/src/math/mod.rs

## Purpose
Defines the `math` module surface, internal helpers, macros, private kernels, and public re-exports for the libm implementation.

## Important APIs/Data Structures
Key macros are `force_eval!` and `i!` for volatile evaluation and indexed array access. Helper functions include `get_high_word`, `get_low_word`, `with_set_high_word`, `with_set_low_word`, and `combine_words`.

## Control Flow
The file conditionally exposes `support` and `generic`, declares private kernel modules, imports private helpers, declares public math modules, and re-exports public functions. Feature-gated blocks expose f16 and f128 APIs.

## Dependencies
Depends on `cfg_if!` and cfg flags such as `unstable-public-internals`, `f16_enabled`, `f128_enabled`, and `debug_assertions`.

## Integration Points
This is the central integration point for all listed math files and their public API names.

## Risks
Changing module visibility or re-export order can break downstream imports. The `i!` macro uses unchecked indexing in non-debug builds.

## Test/Build Signals
No tests in this file; sorted sections are marked for verification comments.
