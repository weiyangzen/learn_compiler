# Research: sources/rust/compiler/rustc_codegen_gcc/src/declare.rs

## Purpose

`declare.rs` centralizes GCC declarations for globals, private globals, entry functions, ordinary functions, and raw libgccjit functions. It manages declaration caches and applies TLS, link sections, ABI-derived parameter types, and selected function attributes.

## Important APIs/Data Structures

- `CodegenCx::get_or_insert_global`, `declare_global`, `declare_global_with_linkage`, `define_global`, `declare_private_global`, and `declare_unnamed_global`.
- `CodegenCx::declare_func`, `declare_entry_fn`, and `declare_fn`.
- `CodegenCx::get_declared_value` looks up cached global addresses.
- Private `declare_raw_fn` creates or reuses a GCC function and records it in `CodegenCx::functions`.
- Non-master `mangle_name` replaces unsupported libgccjit symbol characters.
- `on_stack_function_params` records ABI parameters passed indirectly/on stack for later call adjustment.

## Control Flow

Global declaration methods create libgccjit globals with the requested `GlobalKind`, optionally set TLS model and link section, insert the global address into `globals`, and return the `LValue`. `get_or_insert_global` returns an imported redeclaration when a name is already cached, otherwise declares an exported global.

Function declaration starts from either explicit return/parameter types or a rustc `FnAbi`. `declare_fn` converts the Rust ABI through `fn_abi.gcc_type`, calls `declare_raw_fn`, stores on-stack parameter indexes, and attaches ABI-derived function attributes in master builds.

`declare_raw_fn` reuses an existing cached function name if present. Otherwise it creates GCC parameters named `paramN`, creates the function with the current `CodegenCx::linkage`, optionally attaches a calling convention attribute, stores it in the function cache, and, for `rust_eh_personality` in master builds, emits a weak `__gcc_personality_v0` wrapper that forwards to it.

## Dependencies

- `abi::{FnAbiGcc, FnAbiGccExt}` converts rustc call ABI data into GCC return and argument types.
- `CodegenCx` supplies the GCC context, linkage cell, caches, type helpers, TLS model, and void/i32 types.
- `gccjit` supplies function/global kinds, types, attributes, and rvalue conversion.
- `rustc_span::Symbol` is used for link-section names.

## Integration Points

- `callee.rs` uses `declare_fn` for Rust function instances.
- `context.rs` uses `declare_func`, `declare_entry_fn`, and `declare_fn` for EH personality and C main.
- `consts.rs` uses global declaration APIs for statics and constant globals.
- `common.rs` uses private global declaration for string literals.
- Builder call lowering relies on declared functions being present in `CodegenCx::functions`.

## Risks

- `get_declared_value` only consults `globals`, not functions, and comments note this mismatch.
- `declare_entry_fn` ignores its `fn_type` parameter and hardcodes `i32 (i32, char**)`.
- Duplicate global names return imported declarations rather than the original cached `LValue`, which may be surprising.
- Many function attributes are marked FIXME: calling convention completion, unnamed address, red zone, optimization attributes, non-lazy bind, and invalid casts.
- Non-master symbol mangling is a hack for libgccjit character restrictions and may collide names after replacement.
- The `rust_eh_personality` wrapper exists because aliases were unreliable; this adds another generated symbol path to test.

## Test/Build Signals

- Function ABI tests should cover variadic functions, on-stack parameters, calling conventions, and duplicate declarations.
- Static/global tests should cover TLS, link sections, internal/imported/exported globals, and duplicate symbol names.
- Entry wrapper tests should verify target entry ABI and `main` symbol collision handling.
- EH personality linking tests should confirm the weak `__gcc_personality_v0` wrapper resolves expected GCC-generated references.
- Non-master builds should include symbols with `.`, `$`, or `*` to validate `mangle_name`.
