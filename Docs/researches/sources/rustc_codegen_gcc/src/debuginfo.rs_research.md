# Research: sources/rustc_codegen_gcc/src/debuginfo.rs

## Purpose

`debuginfo.rs` provides partial debug-info support for the GCC backend: source locations, MIR scope bookkeeping, debug location setting on builder operations, and final enabling of libgccjit debug info.

## Important APIs/Data Structures

- `DebugInfoBuilderMethods` implementation for `Builder` handles debug variable address hooks, debug location state, and placeholder variable naming/script references.
- `compute_mir_scopes()` and `make_mir_scope()` build `FunctionDebugContext` scope entries from MIR source scopes.
- `DebugLoc` stores source file, one-based line, and one-based column.
- `DebugInfoCodegenMethods` implementation for `CodegenCx` creates function debug contexts, maps spans to GCC `Location`, and finalizes debug info.

## Control Flow

When debuginfo is enabled, `create_function_debug_context()` creates an initial root scope, then `compute_mir_scopes()` instantiates every MIR source scope. Scopes without variables and without inlining can reuse their parent scope to reduce bloat. `lookup_debug_loc()` converts a `BytePos` into file/line/column, suppressing columns on MSVC. `dbg_loc()` converts real source files into libgccjit locations. `debuginfo_finalize()` enables debug info on the GCC context.

## Dependencies

The file depends on rustc SSA debuginfo traits, MIR source scopes and variable debug info, source maps, `FunctionDebugContext`, `DebugScope`, libgccjit `Location`, `CodegenCx`, and `Builder`.

## Integration Points

`base.rs` calls `cx.debuginfo_finalize()` when debuginfo is requested. `builder.rs` stores `location` and uses it when emitting GCC operations. MIR codegen calls the debug builder methods for variables and current source locations.

## Risks

Most semantic debug metadata is still placeholder: scopes use `()`, variables are not materially created, variable values are ignored, gdb script references are not emitted, and `extend_scope_to_file()`/`dbg_scope_fn()` are not implemented beyond unit return. Inlined-at handling computes a location but lacks real scope metadata. Debug quality is therefore limited mostly to source locations.

## Test/Build Signals

Signals include `-g` builds, stepping through generated code, line-table presence, MSVC column suppression, inlined function spans, local variable visibility, and absence of crashes when full debuginfo requests variable metadata.
