# Research: sources/rust-clippy/clippy_utils/src/higher.rs

## Purpose

`higher.rs` lifts common HIR desugarings and expression patterns into easier-to-use structures for Clippy lints.

## Important APIs/Data Structures

- `ForLoop`, `While`, and `WhileLet` parse desugared loops.
- `If`, `IfLet`, `IfLetOrMatch`, and `IfOrIfLet` parse conditional forms.
- `Range` represents lowered range expressions.
- `VecArgs` reconstructs `vec!` macro arguments.
- `VecInitKind` classifies common `Vec` initializers.
- `binop` maps HIR binary operators back to AST operators.
- `has_let_expr` detects let-expressions inside conditions.

## Control Flow

Each parser function pattern-matches HIR shapes produced by rustc lowering. For loops are recovered from `DropTemps`/`Match`/`Loop` desugaring, ranges from lang-item constructors or structs, `vec!` from expansion diagnostics, and `Vec` initializers from type-relative or default calls. Functions return `None` when the shape is not the expected user syntax.

## Dependencies

The module depends on rustc AST/HIR node shapes, `LateContext`, lang items, diagnostic item matching, macro expansion checks, `ConstEvalCtxt`, and Clippy symbols.

## Integration Points

Many Clippy lints use these higher-level wrappers to avoid hand-matching rustc's lowered HIR for common user constructs like `for`, `if let`, ranges, `vec!`, and `Vec::with_capacity`.

## Risks

The code is tightly coupled to rustc lowering details and diagnostic item names. Desugaring changes can break parsing silently by returning `None`. `Vec` capacity classification depends on constant evaluation and may fall back to expression-based capacity.

## Test/Build Signals

Tests should cover all loop and conditional forms, labeled loops, range variants, `vec![]` forms, `Vec::new`, `Vec::default`, `Default::default`, constant and expression capacities, and conditions containing `let`.
