# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/promote_local_to_const.rs

## Purpose
Implements `promote_local_to_const`, which turns a simple local `let` binding with a const-compatible initializer into a local `const` item and updates references to the new screaming-snake-case name.

## Important APIs/data structures
- `promote_local_to_const(acc, ctx)` is the assist entry point.
- HIR APIs provide local definition resolution, pattern type, module scope, and type display.
- `utils::is_body_const` checks whether the initializer can be used in a const context.
- `Definition::Local(...).usages` finds references to the local binding.
- `stdx::to_upper_snake_case` computes the new const name.
- `SyntaxFactory` creates the const item, name refs, paths, and expressions.
- `utils::replace_record_field_expr` handles record field shorthand rewrites.

## Control flow
1. Finds an `ast::IdentPat` at the cursor and requires it to be a simple identifier pattern.
2. Finds the parent `let` statement and resolves the containing module, local definition, and pattern type.
3. Displays the type as source code in the current module; failure disables the assist.
4. Requires an initializer and rejects non-const initializers.
5. On edit, converts the local name to upper snake case and finds all usages.
6. Replaces normal references with the new name and rewrites record field shorthand references into explicit field expressions when needed.
7. Constructs a local `const NAME: Ty = initializer;` item, optionally adds a snippet tabstop on the name, and replaces the let statement.

## Dependencies
- Depends on HIR type display and local reference search.
- Depends on const-body analysis in shared assist utilities.
- Uses rename-like semantic usage discovery but performs custom replacements rather than invoking full rename.
- Depends on syntax factory output for valid const item construction.

## Integration points
- Registered as `AssistId::refactor("promote_local_to_const")`.
- Uses snippet support from assist config to place the cursor on the generated const name.
- Integrates with record field editing utilities for shorthand-safe changes.

## Risks
- Only simple identifier patterns are supported; destructuring and complex patterns are intentionally rejected.
- Type display can fail for types that cannot be named in the current module.
- Const evaluation eligibility is delegated to `is_body_const`; false positives or negatives there affect assist availability.
- Name conflict checking is not visible in this handler, so generated const names may collide in unusual scopes.

## Test/build signals
- Tests cover simple promotion, type annotation generation, struct/record shorthand behavior, method/self rejection cases, non-simple patterns, non-const initializers, and snippet placement.
- Coverage markers record non-simple identifiers and non-const initializers.
