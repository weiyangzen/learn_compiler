# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/dot.rs

## Purpose
This module completes members after dot access, including fields, tuple fields, methods, `.await`, auto-await member chains, auto-iter method chains, and bare `self`/`this` member completions in method bodies.

## Important APIs/data structures
- `complete_dot` is the main dot-access entry point.
- `complete_undotted_self` suggests fields and methods without explicitly typing `self.` or `this.`.
- `complete_fields` walks autoderef receiver types and emits named and tuple fields.
- `complete_methods` walks method candidates through HIR with a callback.
- It uses `DotAccess`, `DotAccessKind`, `DotAccessExprCtx`, `PathCompletionCtx`, `PathExprCtx`, `Qualified`, `FxHashSet`, and HIR method-candidate callbacks.

## Control flow
`complete_dot` first obtains the receiver type. It suggests `.await` when the receiver can become a future output, and if auto-await is enabled it then completes fields and methods on that output with an `await` receiver prefix. It completes regular fields and methods on the receiver, filtering field completions in call syntax to function/closure fields. If auto-iter is enabled and the receiver is not already an iterator, it tries `iter()` and `into_iter()` receiver transformations and completes methods on the iterator type.

`complete_undotted_self` checks config and trivial unqualified path context, then derives a `self` or `this` receiver from the expression context and emits member completions with an implicit receiver prefix. `complete_methods` deduplicates by function identity, filters excluded traits and `Complete::IgnoreMethods`, and requires a self parameter.

## Dependencies
The module depends on HIR type autoderef, field and tuple-field queries, future/iterator helpers, method candidate iteration, trait visibility/exclusion metadata, and the shared completion rendering methods from `Completions`.

## Integration points
`completions.rs` calls `complete_dot` for `NameRefKind::DotAccess` and `complete_undotted_self` for expression path contexts. It works alongside flyimport and postfix completions for dot positions.

## Risks
Auto-await and auto-iter synthesize receiver chains and can create surprising items if type inference is incomplete. Field deduplication by name across autoderef intentionally hides shadowed fields. Method deduplication by function ID preserves same-name trait methods, which is useful but may increase result volume. The test suite is large because visibility, autoderef, macro expansion, unstable methods, and function fields are all sensitive.

## Test/build signals
This file contains extensive inline tests for field/method completion, stability filtering, visibility and private-editable behavior, local impls, trait methods, tuple fields, macros, bare self/this completions, auto-iter, auto-await, function fields, deref deduplication, and receiver handling. These are strong behavioral signals for the module.
