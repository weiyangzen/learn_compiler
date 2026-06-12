# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/invalid_derive_target.rs

## Purpose
This handler reports `#[derive]` attributes applied to items other than structs, enums, or unions.

## Important APIs/Data Structures
`invalid_derive_target` consumes `hir::InvalidDeriveTarget` and emits stable rustc hard error `E0774`.

## Control Flow
The handler converts `d.range` through semantic display-range mapping and creates a diagnostic with the fixed derive-target message.

## Dependencies
It depends on `DiagnosticsContext` range mapping and crate diagnostic constructors.

## Integration Points
HIR validates derive attribute placement. This renderer supplies the final IDE diagnostic over the invalid attribute range.

## Risks
Range quality depends on HIR's stored range. There is no fix to move or remove the attribute.

## Test/Build Signals
The local test covers `#[derive()]` on a function inside a minicore derive fixture.
