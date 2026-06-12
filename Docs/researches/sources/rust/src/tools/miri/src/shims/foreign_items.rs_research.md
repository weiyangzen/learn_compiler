# Research: sources/rust/src/tools/miri/src/shims/foreign_items.rs

## Purpose
This is the top-level foreign item dispatcher for Miri. It handles allocator shims, Miri-specific externs, common C library functions, LLVM intrinsics, architecture-specific intrinsic routing, native library calls, and platform-specific fallback dispatch.

## Important APIs/Data Structures
`DynSym` wraps a `Symbol` for dynamically resolved symbols such as `dlsym` results. The public `EvalContextExt` trait provides `emulate_foreign_item`, `is_dyn_sym`, `emulate_dyn_sym`, and `lookup_exported_symbol`. The private extension implements `emulate_foreign_item_inner`, the large match over `link_name`.

## Control Flow
`emulate_foreign_item` first handles allocator shim symbols. It then forces the destination allocation and calls the private dispatcher. Results are interpreted via `EmulateItemResult`: return, unwind, already jumped, or unsupported. Unsupported calls fall back to `lookup_exported_symbol`, then terminate as unsupported. The private dispatcher first tries native shared libraries when the `native-lib` feature is active, then handles built-in shims, then math, then Unix or Windows submodule dispatch.

## Dependencies
The file uses rustc ABI/layout APIs, MIR instances, allocator helpers, backtrace helpers, GenMC concurrency hooks, OS-specific shim modules, and optional native-lib support.

## Integration Points
This module is the central integration point for foreign calls from interpretation. Platform files add their shims by implementing their own `emulate_foreign_item_inner`. `lookup_exported_symbol` links foreign calls back into Rust-defined exported symbols while detecting duplicate strong or ambiguous weak definitions.

## Risks
The dispatcher must preserve ABI checking and destination handling for many unrelated features. Symbol clashes are intentionally fatal except for compiler-builtins. C memory shims enforce C's non-null valid-pointer rules even for zero-length operations. Native-library fallback may mask missing shim coverage when enabled.

## Test/Build Signals
Useful signals include Miri tests for `miri_*` externs, C allocation and memory functions, LLVM intrinsic handling, duplicated exported symbols, weak symbol resolution, platform-specific foreign functions, GenMC assume behavior, and unsupported foreign item diagnostics.
