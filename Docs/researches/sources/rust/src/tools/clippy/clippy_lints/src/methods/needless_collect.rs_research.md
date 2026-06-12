# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/needless_collect.rs

## Purpose
This helper implements `NEEDLESS_COLLECT`, warning when an iterator is collected into a container only to immediately perform an operation that can be done on the iterator itself. It covers direct chains like `.collect::<Vec<_>>().len()`, passing a collected value to generic `IntoIterator` APIs, and local `let` bindings that are only consumed through iterator-like follow-up calls.

## Important APIs/Data Structures
- `check(cx, name_span, collect_expr, iter_expr, call_span)` is the main entry point.
- `check_collect_into_intoiterator` detects collected arguments passed to functions/methods whose parameters are generic `IntoIterator`.
- `is_is_empty_sig`, `is_contains_sig`, and `iterates_same_ty` validate method signatures and item types.
- `IterFunction`, `IterFunctionKind`, `ExtraFunction`, `ExtraFunctionSpec`, and `ExtraFunctionSpan` model allowed later uses and collection mutations.
- `IterFunctionVisitor`, `UsedCountVisitor`, and `IteratorMethodCheckVisitor` walk blocks to decide whether a collected local can be replaced.
- `get_captured_ids` detects mutable captures in iterator closures to avoid semantic changes.

## Control Flow
The main check first rejects iterators with non-owning mutable access, because removing `collect` could alter side effects or borrowing. For parent expressions, it handles direct `.len()`, `.is_empty()`, `.contains(..)`, indexing, and collected arguments passed to generic `IntoIterator` calls. Direct suggestions include `count()`, `next().is_none()`, `any(|x| x == ...)`, or `nth(i).unwrap()`.

For `let` bindings, the helper requires a simple binding and a supported collection type (`Vec`, `VecDeque`, `LinkedList`, or `BinaryHeap`). It finds the enclosing block, walks it to locate allowed uses (`into_iter`, `len`, `is_empty`, `contains`) and allowed pre-use mutations (`push`, `push_back`, `push_front`, `extend` depending on collection type). If the collection has no other use and only one real use remains, it emits a multipart suggestion that removes the collection binding and rewrites the use to operate on the original iterator, adding `chain` calls for supported extra mutations.

## Dependencies
This file is deeply tied to `rustc_hir::intravisit`, HIR node relationships, type normalization/projection for `Iterator::Item` and `IntoIterator::Item`, Clippy source/snippet helpers, borrow/capture analysis helpers, diagnostic utilities, and `FxHashMap`/`HirIdSet`.

## Integration Points
`mod.rs` invokes this helper from the `.collect()` branch only when the resolved parent trait is `Iterator`. The helper then inspects the parent HIR node itself, so its behavior depends on exact AST context after dispatch.

## Risks
This is a high-risk lint because it suggests allocation removal across local control flow. Risk controls include rejecting mutable-access iterators, checking collection type, counting uses, disallowing unknown uses, verifying `IntoIterator` item types, and downgrading many suggestions to `MaybeIncorrect`. Loops and conditional loops receive special visitor handling, but complex control flow remains a source of conservatism and missed opportunities.

## Test/Build Signals
Tests should cover direct chains, indexing, `contains`, `is_empty`, generic `IntoIterator` arguments, local bindings with `push`/`extend`, mutable closure captures, loops, multiple uses, and unsupported collection types. Build signals include rustc type-projection APIs, visitor trait signatures, and diagnostic multipart suggestion support.

