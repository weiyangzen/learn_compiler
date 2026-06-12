# Research: sources/rust/src/tools/rust-analyzer/crates/ide/src/view_mir.rs

## Purpose
This IDE debug feature shows MIR for the function, constant, or static body at the cursor. It is aimed at developers inspecting rust-analyzer's internal body lowering.

## Important APIs and Data Structures
`view_mir(db, position) -> String` is the public-to-crate entry point. The helper `body_mir` resolves the containing item into a `hir::DefWithBody` and calls `debug_mir(db)`.

## Control Flow
The helper parses the file with guessed edition, walks ancestors at the cursor offset, skips macro-call syntax nodes, and selects the first castable `ast::Item`. Functions, constants, and statics are converted through `Semantics::to_def`; other item kinds are rejected. The wrapper returns `Not inside a function body` if no MIR-capable body is found.

## Dependencies
The module depends on HIR body definitions and `Semantics`, IDE file positions, syntax ancestor walking, and AST item casts.

## Integration Points
The feature is invoked by the IDE `View Mir` action and delegates MIR formatting to HIR. It is intentionally narrow: macro call ancestors are filtered out to avoid showing MIR for the invocation syntax rather than the surrounding body.

## Risks
The fallback message says function body even though constants and statics are supported. Cursor positions inside nested items or macro expansions may resolve differently from user expectation. Output format stability is controlled by `debug_mir`.

## Test/Build Signals
There are no local tests in the file. Compile-time signals come from HIR and syntax API compatibility. Manual validation should cover function, const, static, non-body item, and macro-adjacent cursor positions.
