# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/extract_variable.rs

## Purpose

This handler implements three related extraction assists: `extract_variable`, `extract_constant`, and `extract_static`. It extracts a selected or cursor-adjacent expression into a preceding `let`, `const`, or `static` binding and replaces the original expression with the generated name.

## Important APIs and Data Structures

- `extract_variable(acc, ctx)` is the single entry point for all three assists.
- `ExtractionKind` models variable, constant, and static extraction, including assist id, label, and generated naming convention.
- `Anchor` determines where the new binding is placed: before a statement, replacing an expression statement, or wrapping a closure/match-arm expression in a block.
- `valid_target_expr`, `extract_token_range_of`, and `peel_parens` normalize selected syntax to extractable expression syntax.
- `hir::TypeInfo`, `HirDisplay`, and `is_body_const` gate const/static extraction and compute explicit type strings.
- `suggest_name::NameGenerator` and `LexedStr` infer candidate names from expressions and string-like literals.

## Control Flow

The handler first determines the extraction target. With an empty selection, it chooses the expression at the cursor or the expression statement before a semicolon. With a range selection, it maps the covering node or token, rejects comments, and handles token-tree selections by descending into macro expansion when possible.

It finds a valid expression, computes the replacement range, rejects unit-typed expressions, and decides whether the extracted initializer needs an added reference because the original expression participated in autoderef-sensitive positions such as field access, method call, call, await, or indexing. It then loops over the three extraction kinds. For const/static extraction, it requires known non-mutable-reference type information and a body-const initializer.

For each applicable kind, it registers a grouped assist. The edit closure creates a binding name, builds the new statement or item, inserts it at the chosen anchor, replaces the original expression with the generated path, wraps expressions in blocks where necessary, and starts rename mode.

## Dependencies

The handler depends on syntax navigation, token trivia skipping, AST factories, HIR type inference, name suggestion helpers, and the local `utils::is_body_const` helper. It also depends on the assist grouping UI through `GroupLabel("Extract into...")`.

## Integration Points

The three visible assists share one grouped code-action source. The handler uses snippet annotations for the generated pattern name and calls `edit.rename()` so clients can immediately rename the binding. It integrates with macro-aware semantic mapping via `ctx.sema.descend_into_macros_single_exact` and original-range recovery.

## Risks

This is a high-risk assist because it changes expression evaluation context. Borrow/reference adjustment must preserve method-call and field-access semantics. Block wrapping must preserve closure and match-arm behavior. Const/static extraction depends on `is_body_const` and type display accuracy. Macro token-tree selection is intentionally constrained and can fail when source and expansion parents do not line up.

## Test and Build Signals

The large test module covers selection and no-selection extraction, variable/const/static variants, expression statements, tail expressions, match guards and arms, closures without blocks, comments, returns and breaks, unit expressions, mutability and references, literals used for names, macros, field shorthand, autoderef-sensitive receiver positions, and const/static inapplicability. `cov_mark` entries verify important branches such as comment rejection, expression-statement replacement, tail-expression insertion, match/closure wrapping, and match guards.
