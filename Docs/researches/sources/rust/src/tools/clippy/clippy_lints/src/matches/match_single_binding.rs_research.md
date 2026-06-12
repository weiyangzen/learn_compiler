# Research: sources/rust/src/tools/clippy/clippy_lints/src/matches/match_single_binding.rs

## Purpose
Detects single-arm irrefutable matches and suggests replacing them with a `let` binding, the body alone, or a scrutinee-plus-body sequence.

## Important APIs/Data Structures
Exports `check(cx, ex, arms, expr)`. `AssignmentExpr` distinguishes parent assignment and local contexts. `VarBindingVisitor` scans later code for uses of bindings introduced by the match arm. Helpers include `is_var_binding_used_later`, `opt_parent_assign_span`, `expr_in_nested_block`, `reindent_snippet_if_in_block`, and `sugg_with_curlies`.

## Control Flow
The checker rejects expansions, matches with not exactly one arm, and refutable patterns. It formats the match body and adds semicolons when statement context requires. Binding, tuple, and struct patterns become `let PAT = SCRUTINEE; BODY`, with special handling when the match itself initializes a local or assignment. Wildcard patterns either drop the scrutinee if it has no side effects or preserve it before the body. Curly braces are added when the replacement needs expression context or later binding uses would otherwise leak.

## Dependencies
Uses HIR parent-node inspection, source snippets and block formatting, refutability and identity-expression helpers, visitor traversal, indentation utilities, and the parent lint `MATCH_SINGLE_BINDING`.

## Integration Points
Called by the broader match lint driver. It emits several context-sensitive suggestions depending on how the match expression is embedded.

## Risks
This is syntax-sensitive and has many context cases. Binding lifetime/scope preservation drives the later-use visitor and optional braces. Applicability is often `MaybeIncorrect`.

## Test/Build Signals
Tests should include local initializers, assignments, expression contexts, wildcard with side effects, identity matches, later binding use, closures/nested scopes, semicolon insertion, nested block formatting, and macro expansion rejection.
