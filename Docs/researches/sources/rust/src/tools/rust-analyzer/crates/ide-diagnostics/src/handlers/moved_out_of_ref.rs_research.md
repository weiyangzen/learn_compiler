# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/moved_out_of_ref.rs

## Purpose
This handler reports moving non-`Copy` values out of references.

## Important APIs/Data Structures
`moved_out_of_ref` consumes `hir::MovedOutOfRef` and uses `HirDisplay` to render the moved type in rustc hard error `E0507`.

## Control Flow
The handler constructs a diagnostic at `d.span` with message `cannot move ... out of reference`. A comment notes spans are broken and precise `Copy` detection is uncertain, and the diagnostic is not marked stable here.

## Dependencies
It depends on HIR type display and crate diagnostic helpers.

## Integration Points
HIR borrow/move analysis supplies the offending span and type. This renderer presents the final diagnostic for dereferences, field moves, statics, and generic copy/non-copy distinctions.

## Risks
The local comment highlights span precision and `Copy` detection as risk areas. Unknown generic types can suppress diagnostics to avoid false positives, which may miss real errors.

## Test/Build Signals
Tests cover field spans, explicit deref, field moves, statics, generic `Copy` behavior, simple no-false-positive cases, unknown types, dyn function calls, match/closure capture, slice-pattern regressions, and closure/ref regressions.
