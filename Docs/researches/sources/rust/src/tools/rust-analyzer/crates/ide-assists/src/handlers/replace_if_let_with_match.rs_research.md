# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/replace_if_let_with_match.rs

## Purpose
This handler implements two reciprocal rewrite assists: `replace_if_let_with_match`, which turns an `if`/`if let` chain into a `match`, and `replace_match_with_if_let`, which turns a two-arm `match` into an `if` or `if let`. It handles boolean conditions, `let` chains, `matches!` macro input, match guards, indentation, and special `Option`/`Result` fallback patterns.

## Important APIs/Data Structures
The public entry points are `replace_if_let_with_match(acc, ctx)` and `replace_match_with_if_let(acc, ctx)`. Core helpers include `make_else_arm`, `pick_pattern_and_expr_order`, `let_and_guard`, `parse_matches_macro`, `pretty_pat_inside_macro`, `binds_name`, `is_sad_pat`, and paren checks for generated scrutinees. It uses `ast::IfExpr`, `ast::MatchExpr`, `ast::Pat`, `ast::Expr`, `ast::MatchArm`, `SyntaxFactory`, and `SyntaxEditor`. Semantic classification flows through `hir::Semantics`, `NameClass`, and `ide_db::ty_filter::TryEnum`.

## Control Flow
`replace_if_let_with_match` first verifies the cursor lies between the `if` start and then-branch start. It walks chained `else if` expressions with `successors`, stores a final `else` block if present, and derives one common scrutinee from `let_and_guard`. Each branch must share that same scrutinee text when it binds a pattern. It then builds match arms from patterns, optional guards, and branch bodies; an else arm is synthesized as `_`, `false`, or a `TryEnum` happy/sad complement where possible.

`replace_match_with_if_let` accepts exactly two arms, rejects unsupported guards, chooses the useful pattern/body order with `pick_pattern_and_expr_order`, and emits either a plain `if`, negated `if`, or `if let`. Empty else bodies are omitted. Both assists reset, dedent, and re-indent AST nodes before replacing the original expression.

## Dependencies
The handler depends on syntax AST editing (`AstNodeEdit`, `IndentLevel`, `SyntaxFactory`, `SyntaxEditor`), semantic type/pattern information from `hir`/`ide_db`, and local utilities `does_pat_match_variant`, `does_pat_variant_nested_or_literal`, `unwrap_trivial_block`, and `wrap_paren`. It also uses `itertools::Itertools` for macro parsing and `std::iter::successors` for chain traversal.

## Integration Points
The assists register through `Assists::add` with `AssistId::refactor_rewrite`. Generated edits are applied to `ctx.vfs_file_id()`. The handler integrates with macro expansion through `ctx.sema.descend_into_macros` and `hir::prettify_macro_expansion`, and with edition-specific behavior by checking `Edition::Edition2024` before allowing guarded `if let` chains from match arms.

## Risks
Scrutinee equivalence is text-based, so semantically equivalent but textually different expressions are intentionally rejected. `parse_matches_macro` only supports one top-level comma and reconstructs source strings, making it sensitive to unusual macro syntax. Pattern ordering is conservative but complex; the code explicitly rejects double-binding cases and ident-pattern inversions that would produce invalid transformations. Indentation and wrapping around nested `else if`, unsafe blocks, or let-chain guards are high-risk formatting areas.

## Test/Build Signals
The file has extensive inline tests covering plain `if`, `if let`, let chains, guards, `matches!`, special `Option`/`Result` complements, nested patterns, macro-origin patterns, indentation, empty wildcard arms, boolean matches, and not-applicable cases. These tests are the primary build signal for correctness because most behavior is syntactic rewriting with semantic assists from rust-analyzer test fixtures.
