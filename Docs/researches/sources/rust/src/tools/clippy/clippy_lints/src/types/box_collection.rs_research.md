# Research: sources/rust/src/tools/clippy/clippy_lints/src/types/box_collection.rs

## Purpose
This helper reports `Box<Collection>` types where the inner standard collection already owns heap storage, making the outer box a redundant allocation.

## Important APIs/Data Structures
The entry point is `pub(super) fn check(cx, hir_ty, qpath, def_id) -> bool`. `get_std_collection` extracts the boxed generic argument and recognizes standard collections or `String`.

## Control Flow
The helper first verifies the outer type is the `Box` lang item. It then inspects the first generic type argument and matches diagnostic names for `HashMap`, `Vec`, `HashSet`, `VecDeque`, `LinkedList`, `BTreeMap`, `BTreeSet`, `BinaryHeap`, or the string lang item. On match it emits a help diagnostic recommending the unboxed collection.

## Dependencies
It uses `qpath_generic_tys`, diagnostic item names, `Box` and `String` lang items, and `span_lint_and_help`.

## Integration Points
`types/mod.rs` invokes this helper for non-body path types when type-changing lints are allowed by `avoid_breaking_exported_api`.

## Risks
The lint is limited to recognized standard collections. It intentionally avoids custom collection-like types and emits help rather than a direct code suggestion.

## Test/Build Signals
Tests should include all recognized collections, `String`, non-collection boxed types, public API suppression, and generic aliases. Build signals include diagnostic-name or lang-item changes.
