# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/generic_default_refers_to_self.rs

## Purpose
This handler reports generic parameter defaults that reference `Self`.

## Important APIs/Data Structures
`generic_default_refers_to_self` consumes `hir::GenericDefaultRefersToSelf` and emits stable rustc hard error `E0735`.

## Control Flow
The function creates a diagnostic at `d.segment` with a fixed message and no fixes.

## Dependencies
It depends on crate diagnostic helpers and HIR's generic-default diagnostic payload.

## Integration Points
HIR detects invalid `Self` references during type/generic analysis; this renderer maps the semantic issue to an IDE diagnostic.

## Risks
Only the offending segment is highlighted, so nested defaults depend on HIR selecting the right segment.

## Test/Build Signals
Tests cover a direct `Self` default and `Self` nested inside another generic type.
