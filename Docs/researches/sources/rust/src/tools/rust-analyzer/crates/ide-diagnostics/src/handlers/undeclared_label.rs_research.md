# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/undeclared_label.rs

## Purpose
This handler reports `break` or `continue` targets that name a label not declared in the reachable lexical loop scope.

## Important APIs/data structures
It consumes `hir::UndeclaredLabel`, formats `d.name`, reports at `d.node`, and emits `DiagnosticCode::RustcHardError("undeclared-label")`.

## Control flow
The function builds a stable diagnostic with the message `use of undeclared label ...`. It does not compute scope locally; the HIR diagnostic already identified the unresolved label.

## Dependencies
The handler depends on HIR label resolution and HIR name display. It otherwise uses only crate diagnostic helpers.

## Integration points
It appears alongside other control-flow diagnostics such as break/continue outside loops. The code string is rust-analyzer-specific rather than a numbered rustc code.

## Risks
No quick fix is offered. Range/message correctness depends on upstream distinction between undeclared labels and unreachable labels across closures, async blocks, and nested loops.

## Test/build signals
Tests cover missing labels on break/continue, valid while-let labels, nested for-loop visibility, function return contexts, and label shadowing cases.
