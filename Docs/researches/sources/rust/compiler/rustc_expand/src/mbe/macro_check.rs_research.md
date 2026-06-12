# Research: sources/rust/compiler/rustc_expand/src/mbe/macro_check.rs

## Purpose

This file validates meta-variable declarations and uses inside a single declarative macro rule before the rule is accepted by `macro_rules` compilation. It checks duplicate binders, free variables in RHS output, variables that escape required repetition depth, and mismatched Kleene operators between binding and use. It also includes a best-effort nested macro detector so macros emitted by macros can be linted without fully expanding arbitrary tokens.

## Important APIs and data structures

- `check_meta_variables(psess, node_id, args, lhs, rhs)` is the file's entry point. It checks optional attribute macro args, the LHS matcher, and the RHS transcriber token tree.
- `Stack<'a, T>` is an immutable linked stack used for Kleene nesting and nested macro state without cloning on every recursive descent.
- `BinderInfo` records the binder span and outermost-first `SmallVec<[KleeneToken; 1]>` repetition stack.
- `Binders` maps `MacroRulesNormalizedIdent` to `BinderInfo`.
- `MacroState` captures the binders and RHS Kleene stack in effect when entering a nested macro definition.
- `NestedMacroState` is a small state machine for recognizing `macro_rules! name { ... }` and `macro name(...) { ... }` patterns in RHS tokens.

## Control flow

`check_meta_variables` builds one binder map for the rule, then runs `check_binders` over attribute args and the primary LHS. `check_binders` recursively descends through delimiters and sequences, pushing `KleeneToken`s for repetitions and inserting `MetaVarDecl` entries. When nested macro checking exposes bare `MetaVar` nodes in a nested LHS, the same function decides whether they are new nested binders or occurrences of outer binders.

After binders are collected, `check_occurrences` walks the RHS. Plain variables and variables referenced inside `MetaVarExpr` are checked through `check_ops_is_prefix`, which searches current and outer macro binder environments and then compares the binder's Kleene stack to the occurrence stack with `ops_is_prefix`. Delimited and sequence RHS regions call `check_nested_occurrences`, which scans for nested macro definitions and dispatches their bodies to `check_nested_macro`.

## Dependencies

The implementation depends on `rustc_ast` token kinds and delimiters, `rustc_session::parse::ParseSess` for diagnostics and lint buffering, `rustc_session::lint::builtin::META_VARIABLE_MISUSE`, `rustc_span::MacroRulesNormalizedIdent`, `smallvec`, and `crate::mbe::{TokenTree, KleeneToken}`. Diagnostics are constructed through `crate::errors`.

## Integration points

`macro_rules.rs` calls `check_meta_variables` from `compile_declarative_macro` after parsing each macro rule's LHS and RHS. The output is only a `Result<(), ErrorGuaranteed>`; this pass does not rewrite the macro. Lints are buffered against the macro definition's `NodeId`, but `buffer_lint` deliberately skips external-crate macros represented by `DUMMY_NODE_ID`.

## Risks

Nested macro recognition is explicitly heuristic. If a nested macro definition is assembled from metavariables, or if macro-looking tokens appear in inert contexts such as `stringify!`, the pass can produce false positives or false negatives. Correctness also depends on preserving Kleene stack order: internal stacks are innermost-first, but `BinderInfo` and `MacroState` store outermost-first vectors for comparison. Any future change to `TokenTree::MetaVarExpr` must keep `for_each_metavar` coverage aligned with occurrence checking.

## Test/build signals

Useful coverage comes from UI tests for duplicate matcher bindings, unknown metavariables, nested `macro_rules!` definitions, repetition count/operator misuse, and `META_VARIABLE_MISUSE` lint emission. Since this file only emits diagnostics/lints, build signals should include both successful macro expansion cases and cases that keep compiling while producing buffered lints.
