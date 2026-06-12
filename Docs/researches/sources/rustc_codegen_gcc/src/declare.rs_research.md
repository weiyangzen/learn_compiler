# Research: sources/rustc_codegen_gcc/src/declare.rs

## Purpose

`declare.rs` centralizes libgccjit declarations for globals, private globals, functions, entry functions, and static definitions, plus local caches that avoid duplicate declarations.

## Important APIs/Data Structures

- `CodegenCx::declare_fn()` converts rustc `FnAbi` to GCC signature data and calls `declare_raw_fn()`.
- `declare_func()` declares an extern function from raw return and parameter types.
- `declare_entry_fn()` declares the platform entry symbol with `argc` and `argv` signature.
- `declare_global()`, `declare_global_with_linkage()`, `declare_private_global()`, `define_global()`, and `get_or_insert_global()` create and cache GCC globals.
- `get_declared_value()` currently looks up names in the global cache.
- `mangle_name()` sanitizes unsupported function-name characters for non-master libgccjit builds.

## Control Flow

Global declaration helpers create a libgccjit global, apply TLS model and link section when relevant, cache its address by name, and return the lvalue. Function declaration routes through `declare_raw_fn()`, which returns a cached function if present or creates parameters, optionally sanitizes the name, constructs a new GCC function using the current `CodegenCx::linkage`, applies calling-convention attributes, caches it, and emits a weak `__gcc_personality_v0` wrapper when defining `rust_eh_personality` under the master feature.

## Dependencies

The file depends on libgccjit function/global APIs, rustc ABI conversion traits from `abi.rs`, `CodegenCx`, HIR symbols, target `FnAbi`, and `BaseTypeCodegenMethods`.

## Integration Points

`callee.rs` uses `declare_fn()` for function instances. `context.rs` uses `declare_func()` and `declare_entry_fn()` for EH personality and C main. `consts.rs` uses global declaration helpers for statics and constant globals. `builder.rs` later consumes declared functions through call lowering.

## Risks

`get_declared_value()` only tracks globals despite comments about functions, which affects duplicate function lookup behavior. Function declaration uses `CodegenCx::linkage` as mutable ambient state, so callers must set it correctly before declaring. Non-master name sanitization can create collisions by replacing `$`, `.`, and `*` with underscores. Several function attributes and red-zone/non-lazy-bind details are FIXME.

## Test/Build Signals

Signals include duplicate function declarations, extern and private globals, TLS globals, custom link sections, entry-wrapper declaration conflicts, EH personality links, non-master builds with symbols containing `$`, `.`, or `*`, and ABI cases with on-stack parameters.
