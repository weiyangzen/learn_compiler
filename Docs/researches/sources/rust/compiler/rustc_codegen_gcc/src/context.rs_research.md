# Research: sources/rust/compiler/rustc_codegen_gcc/src/context.rs

## Purpose

`context.rs` defines `CodegenCx`, the per-codegen-unit GCC backend context. It owns libgccjit context access, cached GCC types, functions, statics, vtables, ABI metadata, target capability flags, and trait implementations that let rustc's generic codegen drive this backend.

## Important APIs/Data Structures

- `CodegenCx<'gcc, 'tcx>` stores the GCC `Context`, rustc `TyCtxt`, codegen unit, primitive types, caches, TLS model, linkage state, current function, and debug/EH state.
- `CodegenCx::new(...)` initializes type mappings and backend caches.
- `rvalue_as_function`, `bitcast_if_needed`, `generate_local_symbol_name`, and integer-type classifier helpers support builder logic.
- `BackendTypes for CodegenCx` defines GCC backend associated types.
- `MiscCodegenMethods` implements vtable cache access, function lookup/addressing, EH personality, session access, CPU/frame hooks, and C main declaration.
- Helper trait impls provide `HasTyCtxt`, `HasDataLayout`, `HasTargetSpec`, `HasX86AbiOpt`, `LayoutOfHelpers`, `FnAbiOfHelpers`, and `HasTypingEnv`.
- `new_array_type` abstracts libgccjit array creation differences.

## Control Flow

`CodegenCx::new` optionally sets the GCC filename for debug info, builds Rust fixed-width integer types from GCC C types while applying alignment from rustc layouts, and either uses native 128-bit GCC types or array-of-two-64-bit fallbacks. It records target support for 128-bit integers and float widths, creates C integer and size types, maps TLS mode, preloads builtin functions such as `abort`, initializes all caches, and finally derives signed `isize` from `usize`.

Function address resolution first checks declared values, otherwise declares or looks up a function through `callee::get_fn`, obtains its address, and records that address/name in function pointer tracking sets. EH personality lookup resolves the Rust lang item when available and non-MSVC-SEH, otherwise declares `rust_eh_personality` or `__CxxFrameHandler3`.

Layout and ABI error handlers translate expected user-facing layout failures into diagnostics, while unexpected ABI failures become span bugs.

## Dependencies

- `gccjit` provides all backend context, type, block, function, location, and rvalue/lvalue types.
- `callee.rs` performs function declaration and cache population.
- `common::SignType` is used when deriving signed `isize`.
- `abi` and `type_of` modules rely on the primitive type cache.
- rustc session, target spec, ABI, typing environment, and layout APIs supply compiler-side metadata.

## Integration Points

- Every listed file in this group either consumes `CodegenCx` directly or through `Builder`.
- `base.rs` constructs one `CodegenCx` per CGU after target capability probing.
- `declare.rs`, `consts.rs`, and `callee.rs` populate the function/global/static caches stored here.
- `builder.rs` uses the context as its deref target and depends on `current_func`, type caches, and pointer/function tracking.
- Debug info uses `BackendTypes::DILocation = Location` while `DIScope` and `DIVariable` remain placeholder `()`.

## Risks

- `rvalue_as_function` uses `unsafe transmute` and only debug-asserts that the function is known.
- In non-master builds, alignment is only applied to 128-bit integers because older libgccjit cannot compare aligned integer types consistently.
- `usize_type` is set to C `size_t` and `isize_type` is derived later; this assumes GCC C type sizes match target Rust layout.
- `set_frame_pointer_type` and `apply_target_cpu_attr` are no-ops.
- Debug associated types for scope and variable are placeholders, limiting debug info fidelity.
- Several caches use libgccjit values as keys; correctness depends on stable equality/hash semantics for those wrapper values.

## Test/Build Signals

- Backend initialization tests should cover targets with and without native `__int128`, varied float type support, TLS models, and integer alignment.
- Function declaration and address tests should verify cache reuse and `normal_function_addresses` recording.
- EH tests should cover Rust personality lang item resolution and MSVC SEH personality fallback.
- Layout/ABI error tests should confirm user-facing fatal diagnostics instead of backend panics.
- Debug builds should verify `context.set_filename` and GCC debug info state when `-C debuginfo` is active.
