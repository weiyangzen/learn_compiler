# Research: sources/rustc_codegen_gcc/src/callee.rs

## Purpose

`callee.rs` resolves a Rust `Instance` into a libgccjit `Function`, declaring it when necessary and caching the result for reuse.

## Important APIs/Data Structures

- `get_fn()` is the exported resolver for function and method items.
- `CodegenCx::function_instances` caches `Instance -> Function`.
- `FnAbiOf::fn_abi_of_instance()` supplies the GCC function signature through `declare_fn()`.
- `attributes::from_fn_attrs()` applies inline, target-feature, and other function attributes.

## Control Flow

`get_fn()` asserts that the instance has no inference or escaping bound variables, obtains the symbol name, and returns a cached function if present. Otherwise it computes the function ABI, declares the symbol as extern through `CodegenCx::declare_fn()`, applies codegen attributes, and under `feature = "master"` computes whether the declaration should have hidden visibility based on generic sharing, reachability, crate export policy, and upstream monomorphization state. The new function is cached before returning.

## Dependencies

This file depends on rustc type instances and ABI layout, `CodegenCx`, function declaration support in `declare.rs`, attribute support in `attributes.rs`, and libgccjit function/visibility attributes under the master feature.

## Integration Points

`CodegenCx::get_fn()` and `CodegenCx::get_fn_addr()` in `context.rs` delegate here. Constant lowering in `common.rs` uses `get_fn_addr()` for function pointers in allocations. The mono-item codegen path relies on predeclared local functions so external declarations here mostly represent other CGUs, upstream crates, or foreign symbols.

## Risks

The branch for an already declared value is unreachable because `get_declared_value()` currently consults only globals, not functions. Several linkage and visibility details are marked FIXME. Hidden-visibility rules are subtle and can affect duplicate monomorphizations or cross-crate generic sharing. Non-master builds skip the visibility adjustment.

## Test/Build Signals

Signals include cross-CGU calls, upstream generic monomorphization, non-generic private functions, foreign function references, function pointer constants, and builds with `-Zshare-generics` or crate types that do not re-export generics.
