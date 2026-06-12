# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/remove_dbg.rs

## Purpose
Implements `remove_dbg`, a quick fix that removes `dbg!` macro calls while preserving the debugged expression value where needed.

## Important APIs/data structures
- `remove_dbg(acc, ctx)` is the assist entry point.
- `compute_dbg_replacement(macro_expr, make)` returns syntax elements to delete and an optional replacement expression.
- `pure_expr(expr)` identifies simple expressions whose standalone `dbg!` statement can be deleted without losing side effects.
- `replace_nested_dbgs(expanded, make)` recursively removes nested `dbg!` calls in replacement expressions.
- Uses `SyntaxEditor`, `SyntaxFactory`, `NodeOrToken`, `Position`, and `match_ast`.
- `syntax::hacks::parse_expr_from_str` parses token-tree arguments as expressions using `Edition::CURRENT`.

## Control flow
1. With empty selection, finds the macro expression at the cursor; with a selection, collects contained macro calls and maps them to parent `MacroExpr`s.
2. Filters collected macros through `compute_dbg_replacement`.
3. Computes one target range covering all delete/replace elements.
4. On edit, inserts replacement expressions before the first element when present, then deletes all marked elements.
5. `compute_dbg_replacement` verifies the macro is `dbg!`, splits token-tree input on commas, parses each argument, and chooses behavior:
   - `dbg!()` becomes deletion in statement contexts or `()` elsewhere.
   - standalone `dbg!(pure, values)` can be deleted.
   - one expression becomes that expression, with parentheses when parent precedence requires.
   - multiple expressions become a tuple.
6. Nested `dbg!` macros inside replacement expressions are recursively expanded.

## Dependencies
- Depends on token-tree parsing and a syntax hack for expression parsing from macro input.
- Uses `itertools::Itertools` for joining token text.
- Uses syntax precedence/parent context logic rather than HIR.

## Integration points
- Registered as `AssistId::quick_fix("remove_dbg")`.
- Can operate on a single macro or many selected macros in one source change.
- Supports macro delimiters `()`, `[]`, and `{}` by inspecting token trees generically.

## Risks
- Parsing macro token input as expressions can fail for complex tokens or edition-specific syntax.
- Side-effect detection for deleting standalone multi-argument `dbg!` is intentionally conservative and only recognizes simple pure expressions.
- Parentheses insertion must preserve precedence when a debugged expression is placed into a larger expression.
- Deleting whitespace around statements requires careful parent/context handling.

## Test/build signals
- Tests cover simple removal, different delimiters, empty `dbg!`, statement deletion, expression replacement, nested `dbg!`, tuple output, precedence wrapping, selected multiple macros, pure-expression deletion, and not-applicable non-dbg macros.
- Build signal is assist fixture tests for before/after source text.
