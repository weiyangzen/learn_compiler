# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unimplemented_builtin_macro.rs

## Purpose
This handler reports built-in macros that rust-analyzer recognizes but does not yet implement.

## Important APIs/data structures
It consumes `hir::UnimplementedBuiltinMacro`, emits `DiagnosticCode::Ra("unimplemented-builtin-macro", Severity::WeakWarning)`, and reports at `d.node`.

## Control flow
The handler directly constructs a stable weak warning with the fixed message `unimplemented built-in macro`.

## Dependencies
The file depends only on crate diagnostics. Macro classification and expansion failure detection happen upstream.

## Integration points
The warning helps explain missing IDE behavior for unsupported built-in macro expansions without treating the source as a hard compiler error.

## Risks
There is no local test module in this file, and there is no quick fix. The diagnostic should be kept weak because it reflects analyzer implementation coverage, not necessarily invalid Rust code.

## Test/build signals
No local tests are present. Build coverage comes from the crate compiling this handler and any upstream macro diagnostic tests elsewhere in ide-diagnostics.
