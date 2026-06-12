# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/break_outside_of_loop.rs

## Purpose
This handler reports `break` or `continue` used outside a valid loop context, including value breaks in invalid positions.

## Important APIs/Data Structures
`break_outside_of_loop` consumes `hir::BreakOutsideOfLoop` and returns rustc hard error `E0268`. The HIR payload carries whether the construct is `break`, whether it is a value break, and the expression pointer.

## Control Flow
The message is selected from `bad_value_break`, `is_break`, and the default continue case. The diagnostic range is the offending expression pointer, converted through `new_with_syntax_node_ptr`.

## Dependencies
This file depends on crate diagnostic helpers and HIR diagnostic data.

## Integration Points
It bridges HIR loop-context validation to IDE diagnostics. It intentionally relies on HIR to know which syntax boundaries, such as closures and async blocks, stop loop lookup.

## Risks
The value-break branch has a separate generic message, and one test notes the type-error message can be poor for value breaks in `for` loops. Boundary behavior must stay aligned with language rules for blocks, try blocks, closures, async blocks, and labels.

## Test/Build Signals
Tests cover top-level misuse, closure and async-block boundaries, pass-through blocks and try blocks, label blocks, value breaks, and a try-block regression.
