# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/malformed_derive.rs

## Purpose
This handler reports derive attributes whose input is not of the form `#[derive(Derive1, Derive2, ...)]`.

## Important APIs/Data Structures
`malformed_derive` consumes `hir::MalformedDerive` and emits stable rustc hard error `E0777`.

## Control Flow
The handler maps `d.range` to a display range and constructs a diagnostic with a fixed explanatory message.

## Dependencies
It depends on `DiagnosticsContext` range mapping and crate diagnostic constructors.

## Integration Points
HIR detects malformed derive input; this file renders the final diagnostic over the invalid attribute syntax.

## Risks
There is no quick fix to rewrite malformed input. The long fixed message must remain aligned with rustc wording.

## Test/Build Signals
The local test covers an invalid `#[derive = "aaaa"]` attribute in a minicore derive fixture.
