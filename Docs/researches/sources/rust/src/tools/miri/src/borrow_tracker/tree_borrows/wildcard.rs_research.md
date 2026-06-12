# Research: sources/rust/src/tools/miri/src/borrow_tracker/tree_borrows/wildcard.rs

## Purpose
This file maintains cached information for Tree Borrows wildcard accesses. It tracks which exposed tags in a tree can perform reads or writes at each location, so wildcard accesses can be classified as local, foreign, either, or impossible without scanning entire trees.

## Important APIs/data structures
`WildcardAccessLevel` represents the strongest exposed access level: `None`, `Read`, or `Write`, ordered by strength. `WildcardAccessRelatedness` represents local, foreign, or ambiguous access origin and can convert to ordinary `AccessRelatedness` when unambiguous. `ExposedCache` wraps a `UniValMap<ExposedCacheNode>`, and each cache node stores counts of locally exposed read-capable and write-capable nodes in its subtree.

## Control flow
`ExposedCache::access_relatedness` compares total exposed nodes in the tree against the exposed nodes in the queried subtree, optionally adding an implicit foreign candidate for wildcard trees and clamping to foreign-only queries. `update_exposure` adjusts read/write counts on the exposed node and all ancestors when a tag's access level changes. `Tree::expose_tag` marks a tag exposed and initializes cache counts for every location based on current permissions and protector state. `update_exposure_for_protector_release` recomputes cache levels when a protected exposed tag becomes unprotected.

## Dependencies
The file depends on Tree Borrows node storage (`Tree`, `Node`, `UniValMap`, `UniIndex`), borrow tags, `AccessKind`, and permission methods such as `strongest_allowed_local_access`. With `expensive-consistency-checks`, it also depends on `GlobalState` protected-tag tracking.

## Integration points
Wildcard access handling consults `ExposedCache` to choose the Tree Borrows transition relatedness for exposed tags. Tree mutation paths must call exposure update hooks whenever exposure, permission strength, parentage, or protector state affects cached counts.

## Risks
Counts are `u16`, so unexpectedly many exposed tags in one subtree could overflow. The cache must remain synchronized with permission changes and node removals; missing updates can misclassify wildcard accesses and produce false UB or missed UB. `EitherAccess` requires downstream code to handle ambiguity conservatively.

## Test/build signals
The strongest direct signal is `verify_wildcard_consistency` under `expensive-consistency-checks`, which recomputes expected counts from nodes, permissions, and protected tags. Normal Tree Borrows wildcard/exposed-tag tests provide behavioral coverage.
