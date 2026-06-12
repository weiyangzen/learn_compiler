# Research: sources/rust/src/tools/clippy/clippy_lints/src/entry.rs

## Purpose
Implements `MAP_ENTRY`, a performance lint that detects `HashMap`/`BTreeMap` `contains_key` checks followed by matching `insert` calls and suggests use of the entry API.

## Important APIs/Data Structures
`HashMapPass` is a `LateLintPass`. `MapType` chooses names and `Entry` paths. `ContainsExpr` records negation, map, key, and syntax context. `InsertExpr`, `Insertion`, `Edit`, `InsertSearcher`, and `InsertSearchResults` model candidate rewrites and track whether suggestions are safe.

## Control Flow
`check_expr` parses an `if`, extracts a `contains_key(&key)` condition, searches then/else branches for compatible inserts, and builds either `or_insert`, `or_insert_with`, `if let Entry`, or `match Entry` suggestions. `InsertSearcher` walks branch HIR, invalidating suggestions for map reuse before insertion, key mismatch, loops, inline asm, unsafe closure movement, macro context mismatch, and lock-guard awaits.

## Dependencies
Heavily uses `clippy_utils` source snippets, spanless expression equality, move-to-closure checks, type `Copy` checks, async desugaring, and rustc HIR visitors.

## Integration Points
Runs on late expression traversal and recognizes standard `hashmap_*`/`btreemap_*` diagnostic names. It integrates with `std::collections::{hash_map, btree_map}::Entry` paths in suggestions.

## Risks
Entry rewrites can alter ownership, evaluation timing, lock lifetime, and return types. The code intentionally falls back to help when key movement or complex control flow prevents a machine fix.

## Test/Build Signals
Coverage should include negated/non-negated conditions, then/else variants, single insert `or_insert`, block closure extraction, non-`Copy` key reuse, map reuse, loops, awaits with mutex guards, and macro spans.
