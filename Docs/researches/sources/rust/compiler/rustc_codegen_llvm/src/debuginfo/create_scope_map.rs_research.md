# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/create_scope_map.rs

## Purpose

This file translates MIR `SourceScope`s into LLVM debug scopes and inline-call locations for a single function. It fills the `FunctionDebugContext` scope map used later when attaching debug locations and variable debug information.

## Important APIs/Data Structures

`compute_mir_scopes` is the entry point. It receives `CodegenCx`, the monomorphized `Instance`, the MIR body, and a mutable `FunctionDebugContext`.

`make_mir_scope` recursively materializes a single MIR source scope. It uses `DenseBitSet<SourceScope>` to track instantiated scopes, an optional bitset of scopes containing variables, and a `FxHashMap<BytePos, u32>` to assign discriminators for repeated macro-generated inline callsites.

The produced values are `DebugScope` records containing `dbg_scope`, optional `inlined_at`, and source-file byte bounds.

## Control Flow

`compute_mir_scopes` first records scopes that have variables when full debuginfo is enabled. It then walks every MIR source scope and calls `make_mir_scope`, which recursively ensures parents exist before children.

The root scope is treated as the function itself and annotated with the source file boundaries. Non-root scopes without variables and without inline information are collapsed to their parent scope to avoid unnecessary debuginfo bloat.

For inlined scopes, the callee instance is instantiated with the caller's generic arguments and normalized. The file reuses or creates a function scope for the inlined callee. For lexical scopes, it calls `LLVMDIBuilderCreateLexicalBlock`.

When an inline callsite is present, the callsite span is hygiene-collapsed, adjusted into the parent scope, converted to a `DILocation`, and optionally cloned with a base discriminator when multiple inlines share the same source byte position.

## Dependencies

The code depends on MIR source scopes and variable debug info, ABI lookup for inlined callees, source-map lookup through `CodegenCx`, LLVM DIBuilder FFI calls, hygiene span collapsing, and `metadata::file_metadata`.

## Integration Points

`debuginfo/mod.rs` calls this from `create_function_debug_context`. The generated scope map is later consumed by MIR codegen when creating variable descriptors and debug locations for instructions.

## Risks

Inlining through macros can produce repeated source positions; missing discriminators can violate LLVM IR verification or collapse distinct inline locations. Scope elision must preserve scopes needed for variables and inline chains. Incorrect generic instantiation would attach inlined code to the wrong callee debug scope.

## Test/Build Signals

Signals include LLVM IR verification for inlined debuginfo, debugger backtraces showing correct inline frames, variable visibility under full debuginfo, and reduced scope emission under limited debuginfo.
