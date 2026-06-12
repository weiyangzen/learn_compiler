# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_macro_call.rs

## Purpose
This handler reports macro invocations whose path cannot be resolved.

## Important APIs/data structures
It consumes `hir::UnresolvedMacroCall`, uses `d.range`, `d.path`, and `d.is_bang`, and emits `DiagnosticCode::RustcHardError("unresolved-macro-call")`.

## Control flow
The handler converts the supplied file range into a display range, formats the macro path with a `!` suffix for bang macros, and constructs the diagnostic.

## Dependencies
It depends on upstream macro resolution and path display through HIR. No local syntax traversal or fixes are used.

## Integration points
It covers legacy-scope and module-scope macro lookup failures in the diagnostics pipeline.

## Risks
The diagnostic range is supplied by HIR rather than recomputed here, so precise highlighting depends on upstream range choice. No import/create-macro fix exists.

## Test/build signals
Tests cover simple unresolved macros, path-range highlighting, legacy macro scope, module macro scope, and resolved macro cases.
