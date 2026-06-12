# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/utils.rs

## Purpose

This file contains shared utility functions for LLVM debuginfo generation. It provides accessors for the debug context and DIBuilder, helper construction for DI arrays, namespace lookup, local-unit visibility, and wide-pointer classification.

## Important APIs/Data Structures

`is_node_local_to_unit` approximates whether a definition should be marked local to the compilation unit by checking `!tcx.is_reachable_non_generic(def_id)`.

`create_DIArray` wraps `LLVMDIBuilderGetOrCreateArray`. `debug_context` unwraps `CodegenCx::dbg_cx`, and `DIB` returns the current `DIBuilder`.

`get_namespace_for_item` maps an item to its parent namespace. `WidePtrKind` distinguishes slice-like and trait-object-like wide pointers. `wide_pointer_kind` returns `Slice`, `Dyn`, or `None` for a pointee type.

## Control Flow

`wide_pointer_kind` asks the type context for the codegen tail type, obtains its layout, and returns `None` for sized tails. Unsized `str` and slices map to `Slice`; dynamic trait objects map to `Dyn`; foreign types are asserted to remain thin and return `None`. Any other unsized tail is treated as an internal inconsistency.

The other helpers are direct wrappers or simple lookups.

## Dependencies

The module depends on type layout queries, `struct_tail_for_codegen`, namespace handling, LLVM DIBuilder APIs, and the presence of `CodegenCx::dbg_cx`.

## Integration Points

`metadata.rs` uses `wide_pointer_kind` to describe fat pointers as structs with data and metadata fields. Most debuginfo files use `DIB`, `debug_context`, and `create_DIArray` for DI node construction.

## Risks

`DIB` and `debug_context` unwrap the debug context, so callers must already know debuginfo is active. A wrong wide-pointer classification changes debugger-visible layout for references, raw pointers, and `Box` to unsized values.

## Test/Build Signals

Signals include correct debugger fields for `&[T]`, `&str`, and `&dyn Trait`, and no panics when debuginfo helpers are called under active debug contexts.
