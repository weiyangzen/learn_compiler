# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/invalid_lhs_of_assignment.rs

## Purpose
This handler reports compound assignments whose left-hand side cannot be assigned to.

## Important APIs/Data Structures
`invalid_lhs_of_assignment` consumes `hir::InvalidLhsOfAssignment` and emits stable rustc hard error `E0067`.

## Control Flow
The function directly constructs a diagnostic at `d.lhs` with the fixed message `invalid left-hand side of assignment`.

## Dependencies
It depends on crate diagnostic helpers and HIR diagnostic data.

## Integration Points
HIR decides which assignment targets are invalid. This handler maps that result into the IDE diagnostics stream.

## Risks
The distinction between destructuring assignment with `=` and compound assignment is semantic and must be handled by HIR. This renderer has no special-case logic or fixes.

## Test/Build Signals
Tests cover unit struct literals, record struct literals, valid destructuring assignment, and invalid destructuring compound assignment.
