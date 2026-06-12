# Research: sources/rust/compiler/rustc_ast_ir/src/visit.rs

## Purpose
This file defines the result abstraction and helper macros used by generated visitor walkers. It makes AST traversal work uniformly for infallible visitors, `ControlFlow` short-circuiting visitors, and `Result<(), E>` fallible visitors.

## Important APIs/Data Structures
- `VisitorResult` abstracts over visitor return types with `output`, `from_residual`, `from_branch`, and `branch`.
- Implementations exist for `()`, `ControlFlow<T>`, and `Result<(), E>`.
- `try_visit!` short-circuits a visitor method when its result branches.
- `visit_opt!`, `walk_list!`, and `walk_visitable_list!` implement common traversal patterns.

## Control Flow
Visitor methods return a `VisitorResult`. Walkers wrap recursive calls in `try_visit!`, which calls `VisitorResult::branch`; a `Continue` proceeds, while a `Break` returns a residual converted back to the visitor result type. The helper macros expand this pattern over optional values and lists.

## Dependencies
The module depends only on `core::ops::ControlFlow`. The `()` residual uses `!` under the `nightly` feature and `core::convert::Infallible` otherwise.

## Integration Points
`rustc_ast/src/visit.rs` re-exports and uses these helpers in its generated visitor code. Other IR visitor implementations can use the same macros for consistent short-circuit behavior.

## Risks
Macro hygiene and `$crate` paths are important because the macros are exported for use from downstream crates. The `VisitorResult` contract assumes output type `()` on successful continuation; expanding it to value-producing visitors would require a larger redesign.

## Test/Build Signals
No direct tests are present. Compilation of visitor-heavy crates validates macro expansion. Short-circuiting behavior should be covered by visitors that return `ControlFlow` or `Result`.
