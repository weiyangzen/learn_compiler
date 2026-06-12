# Research: sources/rust/compiler/rustc_codegen_gcc/src/debuginfo.rs

## Purpose

`debuginfo.rs` supplies the GCC backend's debug info hooks. It creates source locations and MIR debug scope maps, toggles GCC debug info emission, and provides skeletal implementations for variable and scope metadata.

## Important APIs/Data Structures

- `DebugInfoBuilderMethods for Builder` implements variable location/value hooks, GDB script references, variable naming, and current debug location management.
- `DebugLoc` records source file, 1-based line, and 1-based column.
- `compute_mir_scopes` and `make_mir_scope` populate rustc `FunctionDebugContext` scope entries from MIR `SourceScope` data.
- `CodegenCx::lookup_debug_loc` maps a `BytePos` to `DebugLoc`.
- `DebugInfoCodegenMethods for CodegenCx` implements function debug-context creation, finalization, debug variables, scope lookup, and debug locations.

## Control Flow

When debug info is requested, `create_function_debug_context` creates an initial root `DebugScope`, allocates one scope entry per MIR source scope, and calls `compute_mir_scopes`. Scope computation first marks scopes containing variables when full debug info is active. It then instantiates every MIR source scope, recursively ensuring parent scopes exist.

`make_mir_scope` maps empty non-inlined scopes to their parent to avoid bloat, records root scope file bounds, and otherwise creates a placeholder `dbg_scope = ()` plus a GCC source `Location` for inlined callsites. `dbg_loc` uses `lookup_debug_loc` and builds a libgccjit source location for real files, or `Location::null()` for non-real file names.

Builder-side `set_dbg_loc` and `clear_dbg_loc` update `Builder.location`, which later builder methods pass into libgccjit operations. `debuginfo_finalize` enables GCC debug info on the context.

## Dependencies

- `rustc_codegen_ssa::mir::debuginfo` supplies `FunctionDebugContext`, `DebugScope`, and variable kinds.
- MIR `Body`, `SourceScope`, var debug info, spans, and source map APIs supply source structure.
- `gccjit::Location` is the actual backend location type.
- `Builder` and `CodegenCx` provide integration with codegen operations and session options.

## Integration Points

- `base.rs` calls `cx.debuginfo_finalize()` after defining mono items when `-C debuginfo` is not `None`.
- `builder.rs` consumes `Builder.location` while creating GCC operations.
- Rustc generic MIR debug lowering can call the builder variable hooks and codegen context methods.
- `CodegenCx::new` in `context.rs` sets the GCC filename for debug builds under `feature = "master"`.

## Risks

- `DIScope` and `DIVariable` are `()` placeholders, so lexical scope and variable metadata are largely not represented.
- `create_dbg_var`, `dbg_scope_fn`, and `extend_scope_to_file` are effectively stubbed.
- `dbg_var_value`, variable naming, and GDB debug scripts are unimplemented or no-op.
- Inlined scope handling computes locations but does not preserve full scope metadata.
- Column information is intentionally omitted for MSVC-like targets.
- Debug info fidelity is therefore limited mostly to source locations on generated GCC operations.

## Test/Build Signals

- `-C debuginfo=1/2` builds should verify that GCC debug info is enabled and operations carry file/line locations.
- Debugger tests for local variables, lexical scopes, inlined frames, and vtable debug info should expose missing metadata.
- Source-map tests should cover real files, remapped paths, macro/non-real file names, and MSVC column behavior.
- MIR with variable debug info under full debug mode should exercise `compute_mir_scopes`.
