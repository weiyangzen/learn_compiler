# Research: sources/rust/compiler/rustc_codegen_ssa/src/debuginfo/type_names.rs

## Purpose

`debuginfo/type_names.rs` computes stable, debugger-friendly type and vtable names for codegen debuginfo. It supports Rust-like names for most targets and C++-like names for MSVC targets so NatVis and native debuggers can parse generated type names.

## Important APIs and Data Structures

- `compute_debuginfo_type_name` is the public entry point for type names.
- `push_debuginfo_type_name` recursively formats Rust types into an output string.
- `VTableNameKind` distinguishes vtable global variable names from vtable type names.
- `compute_debuginfo_vtable_name` formats names for vtable globals and vtable type metadata.
- `push_item_name` and `push_generic_args` are public append-style helpers.
- Internal helpers handle coroutine labels, disambiguated special names, constants, associated type terms, closure/coroutine names, angle-bracket spacing, separators, and MSVC enum fallback names.
- `cpp_like_debuginfo` returns true for MSVC-like targets.

## Control Flow

`compute_debuginfo_type_name` creates a result buffer and a visited set, then delegates to `push_debuginfo_type_name`. The recursive formatter switches on `TyKind`: primitives map to literal names, ADTs include item paths and generic args, tuples/arrays/slices/pointers/references/dyn traits get target-specific syntax, function pointers are formatted either as Rust `fn(...) -> ...` or C++ pointer syntax, and closure/coroutine types use disambiguated synthetic environment names.

For MSVC enum and coroutine cases that cannot use C-like enum debuginfo, the formatter wraps the inner name in `enum2$<...>`. Dynamic trait names normalize principal trait refs, include associated type projection bounds, sort auto traits, and adjust separators for C++-like versus Rust-like output. Generic constants are rendered directly for primitive known values and otherwise as a stable 64-bit hash marker.

`compute_debuginfo_vtable_name` formats `<Type as Trait>::{vtable}`-style names or C++-like `impl$<Type,Trait>::vtable$` names, including generic trait args where present.

## Dependencies

The file relies on `rustc_middle::ty` for type and generic argument introspection, `rustc_hir::definitions` for item path components, coroutine metadata from HIR, stable hashing for fallback const names, and `crate::debuginfo::wants_c_like_enum_debuginfo` for enum formatting decisions.

## Integration Points

Backends call these helpers while creating type metadata and vtable debuginfo. `meth::get_vtable` invokes backend hooks that may use vtable names from this module. MSVC NatVis integration depends on the C++-like naming scheme and on avoiding parser pitfalls such as adjacent `>>`.

## Risks

Type-name generation must avoid infinite recursion for recursive function-like types and must only receive monomorphic, normalized codegen types for most cases. MSVC parsing constraints are fragile: separators, `$` markers, and inserted spaces before nested closing brackets are semantically important for debugger tooling. Hash fallback for unsupported const names is deterministic but not human-friendly and carries theoretical collision risk.

## Test and Build Signals

Signals include debuginfo tests for generic ADTs, dyn traits with auto traits and associated types, arrays with const params, closures, async functions, coroutines, recursive function types, vtable names, and MSVC NatVis rendering. Cross-target comparison between MSVC and non-MSVC debug output is especially useful.
