# Research: sources/rust/compiler/rustc_codegen_ssa/src/mir/debuginfo.rs

## Purpose

`debuginfo.rs` converts MIR source scopes and variable debug metadata into backend debug locations, variable declarations, stack spills, fragments, and debug-value updates. It keeps source spans, inlining information, local variables, constants, and projected variable fragments connected during MIR codegen.

## Important APIs and data structures

- `FunctionDebugContext` stores `DebugScope` entries for MIR source scopes and inlined function scopes.
- `DebugScope` stores the backend scope, optional inlined-at location, and file byte range for span-to-file correction.
- `PerLocalVarDebugInfo` stores per-local variable name, source info, backend debug variable, fragment range, and projection.
- `ConstDebugInfo` stores debug metadata for constant variables that need to be emitted through a spilled operand.
- `DebugInfoOffsetLocation` abstracts offset calculation over both real `PlaceRef` values and layout-only `TyAndLayout` values.
- `calculate_debuginfo_offset` computes direct and indirect offsets for supported debug projections.
- `FunctionCx` methods include `set_debug_loc`, `debug_new_val_to_local`, `debug_poison_to_local`, `debug_introduce_local`, `debug_introduce_locals`, and `compute_per_local_var_debug_info`.

## Control flow

Before local introduction, `compute_per_local_var_debug_info` partitions MIR `var_debug_info` by base local and gathers constant debug entries. It creates backend debug variables when full debuginfo is enabled, reuses argument debug variables when applicable, handles MSVC scalar-pair argument quirks, and computes composite fragment ranges.

During local introduction, `debug_introduce_local` assigns backend value names when names are enabled, builds fallback unnamed argument debug entries when needed, spills operand locals to stack for debuginfo unless special cases forbid it, and calls `debug_introduce_local_as_var` for each variable mapping. Constants are similarly spilled in `debug_introduce_locals`.

When a local receives a new value, `debug_new_val_to_local` recomputes the relevant projection offset and emits `dbg_var_value` for each associated debug variable. `set_debug_loc` maps MIR `SourceInfo` to a backend span and debug location through `adjusted_span_and_dbg_scope`.

## Dependencies

The file depends on MIR source scopes and `VarDebugInfo`, type layouts, `OperandRef`, `PlaceRef`, `LocalRef`, debug configuration (`DebugInfo`), target/MSVC properties, backend debug trait methods, and span hygiene/source-map utilities.

## Integration points

- `mod.rs` calls `compute_per_local_var_debug_info` before locals are allocated and `debug_introduce_locals` after allocation.
- `block.rs`, statement lowering, and other MIR emitters call `set_debug_loc` before emitting code for MIR locations.
- Local updates through calls and assignments can trigger `debug_introduce_local` or `debug_new_val_to_local`.
- Constant debug values depend on `constant.rs` evaluation and `OperandRef` storage semantics.

## Risks

- Debug projection support is intentionally limited; unsupported projections are expected to have been filtered by MIR debuginfo validation.
- Operand spilling improves debuginfo but can create invalid backend code for naked functions or unsupported scalable vector predicate types, so those cases are skipped.
- MSVC CodeView cannot represent some complex offset expressions, requiring extra pointer allocas for argument fragments.
- Full debuginfo and fewer-names modes intentionally produce different work; changes must preserve both correctness and compile-time behavior.

## Test/build signals

Signals include debuginfo compiletests for locals, arguments, inlined scopes, constants, fragments, composite variables, MSVC CodeView output, naked functions, and scalable vectors on AArch64. Build signals include successful LLVM debug metadata verification and debugger-visible values in target-specific tests.
