# Research: sources/llvm-project/polly/lib/External/isl/isl_union_map.c

## Purpose

`isl_union_map.c` implements concrete `isl_union_map` and `isl_union_set` containers for collections of `isl_map`/`isl_set` objects living in different tuple spaces but sharing a parameter space. It provides construction, reference management, hash-table lookup, parameter alignment, union/intersection/subtraction, domain/range operations, product and composition operations, hull/coalescing operations, predicates, preimage support, printing-adjacent utilities, and list/hash extraction helpers.

## Important APIs and Data Structures

- `struct isl_union_map` stores `ref`, parameter-only `isl_space *dim`, and an `isl_hash_table table` keyed by map tuple space ignoring parameters.
- Creation and lifetime APIs include `isl_union_map_empty_ctx()`, `isl_union_map_empty_space()`, `isl_union_map_copy()`, `isl_union_map_cow()`, `isl_union_map_dup()`, and `isl_union_map_free()`, with union-set aliases routed through map/set conversion helpers.
- Entry APIs include `isl_union_map_find_entry()`, `isl_union_set_find_entry()`, `isl_union_map_add_map()`, `isl_union_set_add_set()`, extract/as/list/foreach functions, and `isl_union_map_contains()`.
- Operation dispatch is centralized in `gen_bin_op()`, `match_bin_op()`, `bin_op()`, and `un_op()` with control structs for matching spaces, filtering, and applying `isl_map` callbacks.
- Exported operations cover set-like union/intersect/subtract/gist, domain/range restriction, apply-domain/range composition, products, lexicographic comparisons, reverse/wrap/curry/factor/deltas/identity, preimages under affine functions, and predicates such as subset/equality/disjoint/empty/single-valued/injective/bijective/identity.

## Control Flow

Most public operations first align parameters between inputs using `isl_union_map_align_params()`. That function builds an `isl_reordering`, realigns every map, and replaces the container parameter space. Adding a map checks empty maps, aligns parameters when needed, obtains a copy-on-write union map, finds or reserves a hash entry by tuple hash, and either stores the map or unions it with the existing map in the same space.

Binary operations use one of two patterns. `gen_bin_op()` iterates over the first table, transforms a map space into the expected matching space in the second union, and either combines matching maps or keeps unmatched maps for subtract-style operations. `bin_op()` performs all-pairs operations where matching is based on input/output tuple compatibility rather than a direct hash lookup. Unary operations go through `un_op()`, which optionally filters entries, applies an `isl_map` callback, and either replaces entries in-place or collects them into a new union.

Predicate and analysis routines iterate over hash entries with early abort state. Preimage routines align affine expressions to union parameters, match maps by domain/range/set tuple space, apply the requested preimage callback, and drop empty results. The lex-at-multi-union-pw-aff flow intersects explicit domains, extracts domain/range functions for each map, builds order maps, and intersects them with the original maps.

## Dependencies

The file depends on private map, space, id, affine, maybe-map, and union-map headers, `isl/hash.h`, public `isl/map.h`, `isl/set.h`, and `isl/union_set.h`. It includes several small conversion implementation files (`bset_from_bmap.c`, `set_to_map.c`, `set_from_map.c`, `uset_to_umap.c`, `uset_from_umap.c`, `set_list_from_map_list_inl.c`) and template files for single-reference checks, named parameter checks, dropping unused params, and project-out helpers.

## Integration Points

This is the central implementation behind the public union map/set API used by Polly's bundled isl. It integrates with lower-level `isl_map` and `isl_set` operations by applying them per tuple space, with `isl_union_pw_multi_aff` and `isl_multi_union_pw_aff` through identity/domain/preimage/order-at helpers, and with generic list/hash infrastructure through map/set list builders and hash visitors.

## Risks

The main risks are parameter alignment and hash-table key correctness. Map tuple hashes intentionally ignore parameters, but parameter realignment changes map spaces and must keep the container parameter space consistent. Many callbacks consume owned objects and rely on isl's `__isl_take` ownership discipline; missed frees or double frees are easy in error paths. Filtered unary operations can drop maps silently, so callers must choose filters that match documented semantics. Predicate loops use `isl_stat_error` for both actual errors and early termination, so companion state fields must disambiguate failures.

## Test and Build Signals

Build signals include successful compilation of this C file with all included templates and conversion snippets. Behavioral signals include tests for union construction from maps/sets, parameter alignment, extraction by space, set operations with parameter-domain special cases, domain/range restriction and subtraction, apply/product/lex operations across compatible and incompatible spaces, preimage APIs for `pw_multi_aff`, `multi_aff`, `multi_pw_aff`, and `union_pw_multi_aff`, and predicates on empty, disjoint, identity, single-valued, injective, and bijective unions.
