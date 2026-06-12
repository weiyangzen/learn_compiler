# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/unresolved_ident.rs

## Purpose
This handler reports expression-position identifiers that do not resolve to any value in scope.

## Important APIs/data structures
It consumes `hir::UnresolvedIdent`, uses `diagnostics_display_range`, optional in-node subranges, and emits rustc hard error `E0425`.

## Control flow
The handler starts with the display range for the syntax node pointer. If HIR supplied an inner range, such as for format string captures, it offsets that range relative to the node start. It then constructs the diagnostic message `no such value in this scope`.

## Dependencies
The handler depends on HIR name resolution and range information. It has no fix generation.

## Integration points
It supports ordinary unresolved identifiers and embedded ranges inside larger syntax nodes, such as format arguments.

## Risks
Range arithmetic for `in_node_range` must stay aligned with the base syntax range. No quick fixes are offered for imports or declarations.

## Test/build signals
Tests cover format string captures, missing and present locals, and unresolved `self` value positions.
