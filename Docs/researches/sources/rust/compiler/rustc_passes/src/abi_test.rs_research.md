# Research: sources/rust/compiler/rustc_passes/src/abi_test.rs

## Purpose
This file implements the internal `#[rustc_abi(...)]` testing pass. When `rustc_attrs` is enabled, it finds annotated functions, associated functions, and type aliases, dumps computed function ABI details, or asserts that two function pointer ABIs are equivalent.

## Important APIs/Data Structures
- `test_abi(tcx)` is the pass entry point.
- `RustcAbiAttrKind` selects `Debug` or `AssertEq` behavior.
- `dump_abi_of_fn_item` handles function and associated function items.
- `dump_abi_of_fn_type` handles type aliases to function pointers or pairs of function pointers.
- `unwrap_fn_abi` converts `fn_abi_of_instance` or `fn_abi_of_fn_ptr` results into `FnAbi` or emits a fatal layout diagnostic.
- `test_abi_eq` compares ABI convention, arguments, variadic state, fixed count, unwind behavior, return ABI, and argument ABIs.

## Control Flow
`test_abi` exits early unless the `rustc_attrs` feature is enabled. It walks HIR crate definitions, searches for `RustcAbi` attributes, and dispatches by `DefKind`. Function items are resolved to an `Instance` under a post-analysis typing environment and passed to `tcx.fn_abi_of_instance`. Type aliases are first checked for well-formedness with `ensure_wf`; debug mode expects a function pointer alias, while assert-eq mode expects a two-field tuple of function pointers and compares their computed `FnAbi` values.

## Dependencies
The file depends on HIR attribute lookup, `DefKind`, `LocalDefId`, type context APIs, `GenericArgs`, `Instance`, `Ty`, layout `FnAbiError` and `LayoutError`, target `FnAbi`, spans, and local diagnostics from `crate::errors`. It also calls `super::layout_test::ensure_wf`.

## Integration Points
The pass integrates with HIR attributes, type queries, ABI layout queries, diagnostic emission, and feature gating. It is intended for compiler tests that deliberately use internal attributes to inspect or compare ABI lowering.

## Risks
The pass emits fatal diagnostics for unresolved or invalid ABI layout, which is appropriate for internal testing but high impact if triggered unexpectedly. Type alias handling uses `span_bug!` when the attribute is applied to structurally invalid aliases, relying on earlier validation to prevent user-facing paths. `test_abi_eq` compares selected ABI fields; any new ABI-significant field must be considered here.

## Test/Build Signals
Compiler UI or run-pass tests using `#![feature(rustc_attrs)]` and `#[rustc_abi(debug)]` or `#[rustc_abi(assert_eq)]` are the main behavioral signal. Build signals include successful compilation against `fn_abi_of_instance`, `fn_abi_of_fn_ptr`, `RustcAbiAttrKind`, and layout APIs.
