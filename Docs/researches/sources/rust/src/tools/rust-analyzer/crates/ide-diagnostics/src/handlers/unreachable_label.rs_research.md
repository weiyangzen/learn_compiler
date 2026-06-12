# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unreachable_label.rs

## Purpose
This handler reports labels that exist syntactically but cannot be targeted from the current control-flow boundary, such as across closures or async blocks.

## Important APIs/data structures
It consumes `hir::UnreachableLabel`, formats `d.name`, points at `d.node`, and emits rustc hard error `E0767`.

## Control flow
The function directly constructs a stable diagnostic with the message `use of unreachable label ...`.

## Dependencies
The file depends on upstream HIR label reachability analysis and crate diagnostic helpers.

## Integration points
It complements undeclared-label and break/continue diagnostics by distinguishing labels that exist but are across invalid control-flow boundaries.

## Risks
No fixes are provided. The important semantic risk is correctly modeling boundaries: blocks and try blocks pass through, while closures and async blocks do not.

## Test/build signals
Tests cover async blocks, closures, plain blocks, and try blocks to verify boundary behavior.
