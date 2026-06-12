# Research: sources/rust/compiler/rustc_codegen_llvm/src/common.rs

## Purpose

`common.rs` contains shared LLVM codegen utilities and common backend type definitions. It defines the LLVM backend type aliases for generic contexts, helper constructors for LLVM constants, conversion of rustc interpreter scalars into backend constants, string/byte/struct constant helpers, DLL import lookup, and the `Funclet` structure used for MSVC exception handling operand bundles.

This file is used by many other backend modules because it supplies the small, stable operations that do not belong to a single lowering phase.

## Important APIs and Data Structures

- `Funclet<'ll>` wraps a `cleanuppad` value and its `"funclet"` operand bundle.
- `BackendTypes for GenericCx` maps backend trait associated types to LLVM `Value`, `Type`, `BasicBlock`, and debug-info handles.
- `GenericCx::const_array`, `const_bytes`, `null_terminate_const_bytes`, `const_get_elt`, `const_null`, and `const_struct` provide lightweight constant constructors.
- `ConstCodegenMethods for CodegenCx` implements the full constant surface used by generic codegen.
- `scalar_to_backend` lowers interpreter `Scalar` values, including integers, pointers with provenance, function pointers, vtables, statics, ZST aligned pointers, and type IDs.
- Free helpers include `val_ty`, `bytes_in_context`, `null_terminate_bytes_in_context`, `named_struct`, `get_dllimport`, and `AsCCharPtr`.

## Control Flow

Most constant helpers are direct LLVM calls. `const_str` adds caching: it interns a Rust string into a private unnamed global once per CGU and returns the global pointer plus length.

`scalar_to_backend` is the most involved path. Integer scalars become arbitrary-width integer constants, then are pointer-cast or bitcast depending on the ABI primitive. Pointer scalars decompose provenance and relative offset, inspect the referenced `GlobalAlloc`, and produce an LLVM address. Memory allocations become static globals, functions are resolved through `get_fn_addr`, vtables are converted through their underlying allocation, statics use `get_static`, and type IDs intentionally drop provenance. The final pointer is adjusted with an inbounds byte GEP and then bitcast or ptr-to-int converted according to the destination layout.

`Funclet::new` creates the operand bundle once so calls inside MSVC cleanup/catch pads can attach it cheaply.

## Dependencies

This file depends on `rustc_abi`, `rustc_middle::mir::interpret`, `rustc_codegen_ssa` traits, stable hashing utilities, session DLL import metadata, local `consts::const_alloc_to_llvm`, `context::{GenericCx, SCx, CodegenCx}`, and LLVM FFI wrappers.

## Integration Points

`builder.rs` consumes `Funclet` for calls, invokes, cleanup pads, and catch pads. `consts.rs` reuses byte and named-struct helpers. `callee.rs` uses `get_dllimport`. Most modules use `CodegenCx` through the re-export here. Generic SSA codegen reaches this file through `ConstCodegenMethods`.

## Risks

Pointer scalar lowering is provenance-sensitive and must agree with the interpreter, target data layout, and LLVM address-space model. The ZST aligned-pointer shortcut intentionally emits integer-derived pointers for constants, which must remain consistent with Rust's const semantics. Uninitialized byte handling and string global caching affect object contents and optimization. `Funclet` operand bundles must match LLVM's Windows EH requirements or calls inside funclets will be malformed.

## Test/Build Signals

Signals include constant-evaluation/codegen tests for allocations with relocations, uninitialized bytes, vtables, statics, type IDs, strings, and address-space casts. LLVM verifier and object/link tests should cover MSVC EH funclets and Windows DLL import lookup. Snapshot-style IR tests are useful for constant globals, unnamed address, and stable allocation names.
