# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/namespace.rs

## Purpose

This file builds and caches LLVM debug namespace scopes corresponding to Rust item hierarchy. It also provides the local symbol-name helper used by function and global debuginfo.

## Important APIs/Data Structures

`mangled_name_of_instance` returns `tcx.symbol_name(instance)` and is used when a DI node needs a linkage name.

`item_namespace` returns a `DIScope` for a `DefId`, creating parent namespaces recursively. The cache lives in `CodegenUnitDebugContext::namespace_map`.

## Control Flow

`item_namespace` first checks the namespace cache. If absent, it looks up the definition key, recursively creates the parent namespace when one exists, computes the current namespace name with `type_names::push_item_name`, creates an LLVM namespace through `LLVMDIBuilderCreateNameSpace`, stores it in the cache, and returns it.

The LLVM namespace is created with `ExportSymbols = false`, which is relevant mainly for C++ anonymous namespace behavior.

## Dependencies

The module depends on rustc type-name formatting, `DefId` parent relationships, the debug context utility accessors, and LLVM DIBuilder namespace creation.

## Integration Points

`metadata.rs` and enum metadata request containing scopes for types and globals through `get_namespace_for_item`, which delegates to this file. `debuginfo/mod.rs` uses namespace information when deciding containing scopes for functions and methods.

## Risks

Incorrect parent lookup would place types or functions under the wrong namespace in debugger views. Because the cache is keyed only by `DefId`, it assumes namespace scopes are independent of generic arguments, which matches how namespace DIEs are modeled here.

## Test/Build Signals

Debugger output should show Rust items under expected module paths. Repeated requests for the same namespace should reuse the same metadata, avoiding duplicate namespace DIEs within a CGU.
