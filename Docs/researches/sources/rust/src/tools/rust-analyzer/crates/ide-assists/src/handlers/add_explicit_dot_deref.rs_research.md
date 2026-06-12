# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/add_explicit_dot_deref.rs

## Purpose
This handler rewrites implicit method-call receiver adjustments into explicit reference, raw-reference, and dereference syntax. It is useful for exposing compiler auto-deref/autoref behavior in a method call.

## Important APIs/Data Structures
`add_explicit_method_call_deref` is the handler. `simple_adjust_kind` converts HIR `Adjust` values into local `AdjustKind` variants: `Deref`, `Ref(Mutability)`, and `RefRaw(Mutability)`. `AdjustKind::wrap_expr` builds the corresponding prefix/reference AST expression.

## Control Flow
The assist requires a non-empty selection exactly covering the `.` token of a method call. It retrieves the method call receiver and asks semantic analysis for `expr_adjustments`. Unsupported adjustments (`NeverToAny`, pointer coercions) are dropped. If any simple adjustments remain, the edit repeatedly wraps the receiver expression, parenthesizes the final expression, and replaces the original receiver.

## Dependencies
It depends on HIR adjustment and mutability types, `itertools::Itertools` for collection, `syntax` AST and syntax factory APIs, token macro `T![.]`, and local assist context/accumulator types.

## Integration Points
The assist is registered as `AssistId::refactor_rewrite("add_explicit_method_call_deref")`. It relies on semantic adjustment data from HIR inference and writes a syntax-editor replacement to the current VFS file.

## Risks
The assist is intentionally narrow: selection must be exactly on the dot. Adjustment ordering matters because wrapping is applied in sequence. Pointer coercions are ignored, so suggestions may omit some compiler adjustments. Parenthesizing is conservative but can alter visual style.

## Test/Build Signals
Local tests use `check_assist` and cover shared reference, mutable reference, dereference, raw reference, and combined adjustment cases.
