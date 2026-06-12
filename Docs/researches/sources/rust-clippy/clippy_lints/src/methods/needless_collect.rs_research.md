# Research: sources/rust-clippy/clippy_lints/src/methods/needless_collect.rs

## Purpose
This file implements `NEEDLESS_COLLECT`, a nursery lint that detects iterator collections that are immediately consumed in ways that can use the original iterator directly. It covers direct chains like `.collect::<Vec<_>>().len()`, function arguments that accept `IntoIterator`, indexing, and local temporary collections used once for iteration-like operations.

## Important APIs/Data Structures
The main API is `pub(super) fn check(cx, name_span, collect_expr, iter_expr, call_span)`. Key helper functions include `check_collect_into_intoiterator`, `is_is_empty_sig`, `iterates_same_ty`, `is_contains_sig`, `detect_iter_and_into_iters`, `get_captured_ids`, and usage visitors. `IterFunction` and `IterFunctionKind` model replacement targets such as `IntoIter`, `Len`, `IsEmpty`, and `Contains`. `ExtraFunction`, `ExtraFunctionSpan`, and `ExtraFunctionSpec` model collection mutations like `push`, `push_front`, `push_back`, and `extend` that can be represented as iterator `chain` calls. `IterFunctionVisitor` and `UsedCountVisitor` traverse HIR blocks to count and classify uses.

## Control Flow
The checker first rejects iterator expressions with non-owning mutable access, because eliminating `collect` could change side effects. If the parent is an expression, it looks for immediate `.len()`, `.is_empty()`, `.contains(...)`, indexing, or use as an argument to a generic `IntoIterator` parameter and emits a local replacement. If the parent is a `let` binding, it requires a simple local binding of a supported collection type, finds the enclosing block, detects exactly one relevant later use plus allowed extra mutations, verifies usage counts and iterator-only behavior, then emits a multipart suggestion removing the collect binding and replacing the later use with the original iterator plus any chained extras.

## Dependencies
This lint has broad dependencies: `clippy_utils` diagnostics, snippets, suggestions, type helpers, capture analysis, enclosing-block lookup, function def-id lookup, and symbols; rustc HIR visitor APIs and node structures; rustc type projection and normalization APIs; `FxHashMap`; and `std::borrow::Cow`/`ControlFlow`. It depends on `super::NEEDLESS_COLLECT`.

## Integration Points
`mod.rs` invokes this checker only from the `.collect()` arm after verifying the method belongs to the `Iterator` diagnostic item. The lint interacts with adjacent collect-chain lints such as `iter_cloned_collect`, `map_collect_result_unit`, `format_collect`, `manual_str_repeat`, and `drain_collect`, which are dispatched after this check. It also integrates with rustc trait obligations to identify `IntoIterator` parameters and item types.

## Risks
This is one of the more behavior-sensitive method lints. Removing `collect` can alter evaluation order, borrowing, mutation timing, allocation, and iterator consumption, so the checker contains many side-effect and usage gates. The local-binding path is especially risky because it rewrites multiple spans and must preserve mutations as `chain` expressions. Type projection logic for `Iterator::Item` and `IntoIterator::Item` can produce false negatives if normalization fails. Suggestions for indexing use `.nth(...).unwrap()` and are marked maybe-correct because they consume iterators and can differ from collection indexing semantics.

## Test/Build Signals
High-value tests include immediate `.len()`, `.is_empty()`, `.contains()`, indexing, generic `IntoIterator` arguments, local binding used once, local binding used multiple times, mutation with `push`/`extend`, side-effecting iterators, and mutable captures. Expected UI should verify multipart suggestions and applicability levels. Build failures may surface from rustc HIR visitor changes, type normalization API changes, or associated item projection changes.
