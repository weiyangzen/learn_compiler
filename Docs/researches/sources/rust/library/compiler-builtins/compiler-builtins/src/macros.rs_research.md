# Research: sources/rust/library/compiler-builtins/compiler-builtins/src/macros.rs

## Purpose
Defines shared macros, primarily `intrinsics!`, that generate compiler builtin functions with correct linkage, ABI tweaks, aliases, and optional optimized-C forwarding.

## Important APIs/Data Structures
`intrinsics!` parses function declarations and special attributes: `maybe_use_optimized_c_shim`, `aapcs_on_arm`, `unadjusted_on_win64`, `arm_aeabi_alias`, `ppc_alias`, and memory-related naming controls. It emits weak linkage or platform-specific symbol definitions according to cfg.

## Control Flow
Macro expansion recursively processes functions and attributes. Runtime control flow only appears in generated shim bodies that call optimized C symbols when cfg indicates they exist.

## Dependencies
Depends on Rust macro_rules features, crate cfgs, target/vendor/OS settings, linkage attributes, and ABI feature gates enabled in `lib.rs`.

## Integration Points
Almost every Rust builtin module uses `intrinsics!` to expose ABI symbols. This file centralizes platform conventions so individual modules can look like ordinary Rust functions.

## Risks
A macro regression affects many exported symbols at once. ABI aliasing for ARM, Win64, Apple, PowerPC, and memory symbols is subtle and must match LLVM/libgcc expectations.

## Test/Build Signals
Builds should be run across representative targets. Symbol-list tests should verify weak linkage, unmangled names, aliases, optimized-C shim behavior, and ABI-specific symbol spellings.
