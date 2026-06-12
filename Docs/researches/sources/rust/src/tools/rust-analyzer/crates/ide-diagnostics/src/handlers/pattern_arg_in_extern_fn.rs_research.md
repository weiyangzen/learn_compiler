# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/pattern_arg_in_extern_fn.rs

## Purpose
This handler reports patterns used as parameter declarations inside foreign function declarations, where only simple parameter names are allowed.

## Important APIs/data structures
The entry point consumes `hir::PatternArgInExternFn`, uses `d.node` as the reported syntax pointer, and emits rustc hard error `E0130`.

## Control flow
The function constructs a stable diagnostic with the fixed message "patterns aren't allowed in foreign function declarations". It does not provide fixes because converting a pattern to ABI-safe parameters can require user intent.

## Dependencies
The file depends only on crate diagnostics. Detection of invalid tuple, struct, `ref`, `mut`, and `@` patterns happens upstream in HIR diagnostics.

## Integration points
It is a direct rustc-compatibility handler in the ide-diagnostics pipeline.

## Risks
There is no local guard for whether the node is inside an extern block; the handler trusts HIR. A future fix would need to avoid silently changing ABI or parameter names.

## Test/build signals
Tests cover tuple patterns, tuple-struct and record-struct patterns, second-argument patterns, and non-simple identifier patterns such as `ref a`, `mut a`, and `a @ _`.
