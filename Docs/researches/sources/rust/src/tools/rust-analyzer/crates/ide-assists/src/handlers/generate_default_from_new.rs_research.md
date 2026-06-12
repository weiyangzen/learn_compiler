# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/generate_default_from_new.rs

## Purpose

This handler implements the `generate_default_from_new` generate assist. It adds an `impl Default for Type` after an inherent impl block when the selected method is a zero-argument `new` function.

## Important APIs and Data Structures

- `generate_default_from_new(acc, ctx)` is the assist entry point.
- `generate_default_impl` constructs the generated `impl Default` AST.
- `is_default_implemented` uses HIR and `FamousDefs` to detect whether the self type already implements `Default`.
- `AstNodeEdit`, `IndentLevel`, and `SyntaxFactory` preserve indentation and generate syntax.

## Control Flow

The assist finds an `ast::Fn` at the cursor, requires the function name to be `new`, rejects functions with regular parameters, finds the enclosing `ast::Impl`, and obtains the impl self type. It rejects if `Default` is already implemented or if the `Default` famous definition is unavailable.

The edit closure builds an `impl Default for SelfType` with generic params and where clause derived from the original impl. Defaults are removed from generic parameters because impl generic params cannot specify defaults. The generated `default` method returns `Self::new()`. The new impl is indented to match the original impl and inserted immediately after it.

## Dependencies

The handler depends on syntax AST factories, HIR impl conversion, crate famous definitions, trait-implementation checks, and `itertools::chain` for rebuilding generic parameter lists.

## Integration Points

The assist is registered as `AssistId::generate("generate_default_from_new")`. It edits the current file with a generated AST impl. Tests use minicore default support where trait lookup is required.

## Risks

The assist only checks ordinary function parameters, not every possible semantic issue around `new`; for example, a `new` that is unsafe, const, async, or has unusual receiver syntax may need careful behavior review. Generic reconstruction removes defaults and preserves bounds/where clauses, but complex associated constraints can still be fragile. Returning true when `Default` cannot be found intentionally suppresses the assist, which can look like unexplained inapplicability.

## Test and Build Signals

Tests cover simple generation, multiple structs, structs before and after impls, nested modules, generic params, multiple generics, bounds, where clauses, parameterized `new` rejection, non-`new` rejection, existing `Default` rejection, standalone function rejection, missing default lang item rejection, and missing self type rejection. `cov_mark` checks cover major rejection paths.
