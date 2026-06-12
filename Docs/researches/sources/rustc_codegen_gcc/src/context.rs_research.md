# Research: sources/rustc_codegen_gcc/src/context.rs

## Purpose

`context.rs` defines `CodegenCx`, the central per-CGU state object for the GCC backend. It owns libgccjit context access, cached GCC types, function/static caches, target capability flags, ABI/layout hooks, and rustc backend trait implementations.

## Important APIs/Data Structures

- `CodegenCx<'gcc, 'tcx>` stores the `Context`, `TyCtxt`, current CGU, builtin and declared functions, intrinsic caches, static/function instance caches, vtables, constants, globals, type caches, TLS model, and canonical Rust/C integer and float types.
- `CodegenCx::new()` initializes all cached types and target support flags.
- `BackendTypes` maps rustc backend associated types to libgccjit `Function`, `Block`, `RValue`, `Type`, and `Location`.
- `MiscCodegenMethods` implements function lookup/addressing, EH personality declaration, C main declaration, and backend session access.
- `new_array_type()` abstracts master vs non-master libgccjit array APIs.

## Control Flow

`CodegenCx::new()` optionally sets the GCC filename for debuginfo, creates Rust fixed-width integer types with target ABI alignment, falls back to two-element arrays for unsupported 128-bit integers, maps TLS model, initializes C integer/float types, inserts the `abort` builtin, builds caches, and derives signed `isize` from `size_t`. Later helper methods classify native/non-native integer types, perform bitcasts only when needed, generate private local symbols, and delegate function resolution to `callee.rs`.

## Dependencies

The file depends on libgccjit core types, rustc ABI/layout and target traits, rustc session configuration, monomorphization `CodegenUnit`, `FxHashMap/FxHashSet`, `callee::get_fn()`, `common::SignType`, declaration helpers from `declare.rs`, and ABI calling-convention support under `feature = "master"`.

## Integration Points

`base.rs` constructs `CodegenCx` for each CGU. `builder.rs`, `common.rs`, `consts.rs`, `declare.rs`, `debuginfo.rs`, and `coverageinfo.rs` all extend or consume it through rustc backend traits. The EH personality path integrates with lang items and target-specific MSVC SEH behavior.

## Risks

The context contains many interior-mutable caches whose invariants must match libgccjit type identity. `rvalue_as_function()` uses `transmute` because function values are not modeled cleanly by the API. Unsupported 128-bit integer fallback uses arrays and affects casts, loads, and comparisons. Several methods are placeholders, including target CPU attributes and frame pointer type. Layout/ABI error handling must distinguish fatal user errors from compiler bugs.

## Test/Build Signals

Signals include basic CGU construction, function address constants, EH personality references on unwind and MSVC targets, C entry-wrapper declaration, debug-info filename emission, targets with nonstandard integer alignment, no-native-i128 targets, TLS model selection, and repeated references to the same function/static to verify cache reuse.
