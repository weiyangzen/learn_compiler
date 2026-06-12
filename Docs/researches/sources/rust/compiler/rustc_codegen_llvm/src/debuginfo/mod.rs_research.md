# Research: sources/rust/compiler/rustc_codegen_llvm/src/debuginfo/mod.rs

## Purpose

This is the top-level LLVM debuginfo module. It owns per-CGU debug state, finalizes LLVM debug metadata, implements `DebugInfoBuilderMethods` for instruction/variable annotations, and implements `DebugInfoCodegenMethods` for function scopes, locations, variable descriptors, vtables, and finalization.

## Important APIs/Data Structures

`CodegenUnitDebugContext` holds the LLVM module, owning `DIBuilderBox`, file cache, type map, ADT recursion stack, namespace map, and recursion marker type.

`finalize` emits the optional GDB scripts section and finalizes the debug builder. `CodegenUnitDebugContext::finalize` adds LLVM module flags for DWARF version, CodeView, and debug metadata version.

`DebugLoc` stores source-file, line, and column information derived from `BytePos`.

Builder methods include `dbg_var_addr`, `dbg_var_value`, `set_dbg_loc`, `clear_dbg_loc`, `set_var_name`, and `with_move_annotation`. Codegen methods include `create_function_debug_context`, `dbg_scope_fn`, `dbg_loc`, `create_dbg_var`, `create_vtable_debuginfo`, and `extend_scope_to_file`.

## Control Flow

Debug context creation constructs a DIBuilder and initializes all caches. During function codegen, `create_function_debug_context` skips work when debuginfo is disabled, creates a root function scope with `dbg_scope_fn`, initializes an `IndexVec` of scopes, and calls `compute_mir_scopes`.

`dbg_scope_fn` computes the containing namespace or method type scope, source location, subroutine type, Rust item name, generic template parameters, linkage name, DI flags, and subprogram flags. Inherent impl methods on ADTs can get both a declaration attached to the type and a CU-level function definition.

`dbg_loc` turns spans into `DILocation`s, mapping non-MSVC dummy spans to DWARF line 0. `create_dbg_var` creates argument or local `DIVariable`s with full type metadata. Builder variable methods encode direct/indirect offsets and optional fragments into DWARF expression opcodes before inserting declare or value records.

`with_move_annotation` temporarily replaces the current debug location with an inlined call scope for compiler-generated move/copy profiling annotations, runs a closure, then restores the previous location.

## Dependencies

The module depends on MIR debug abstractions from `rustc_codegen_ssa`, type layout and ABI queries, session debug settings, source maps, LLVM DIBuilder FFI, local metadata/type-name/namespace utilities, GDB section support, and DWARF constants.

## Integration Points

This module is the entry point used by the broader LLVM backend for all debug hooks. It delegates type/file/global/vtable metadata to `metadata.rs`, scope construction to `create_scope_map.rs`, builder ownership to `di_builder.rs`, namespaces to `namespace.rs`, and helper wrappers to `utils.rs`.

## Risks

Function signature metadata differs by debuginfo level and target, especially MSVC workarounds for arrays and zero-sized values. Incorrect inlined locations or scope flags can harm debugger backtraces. Debug state must be finalized once all deferred metadata has been created.

## Test/Build Signals

Signals include successful full and limited debuginfo builds, valid DWARF/CodeView module flags, accurate function names/generic parameters in debuggers, correct variable locations including fragments, and expected behavior for optimized and main-subprogram flags.
