# Research: sources/llvm-project/polly/lib/External/isl/include/isl/schedule_node.h

## Purpose
`schedule_node.h` declares the node-level API for isl schedule trees. It supports navigation, inspection, traversal, band transformation, node insertion/deletion, ordering, grafting, and schedule extraction.

## Important APIs/Data Structures
The key type is `isl_schedule_node`, with node kinds from `schedule_type.h`. APIs include constructors from domain/extension, copy/free, equality, type/parent type, retrieving the containing schedule, descendant/ancestor traversal, tree depth and sibling/child queries, navigation to root/parent/child/siblings, grouping, sequence splicing, band partial-schedule access, band member loop type/coincidence/permutability controls, tile options, band scale/shift/tile/split/sink, node-specific getters for context/domain/expansion/extension/filter/guard/mark, schedule-depth/domain/prefix/subtree schedule queries, insertion of context/partial schedule/filter/guard/mark/sequence/set, cut/delete, order-before/after, graft-before/after, reset user, align params, and print/dump/to-string.

## Control Flow
Node workflows usually start from a schedule root or constructed domain node, navigate to a target node, inspect its type, apply node-type-specific transformations, and then recover an updated schedule. Traversal callbacks allow top-down inspection and bottom-up rewriting.

## Dependencies
It includes `schedule_type.h`, `union_set_type.h`, `aff_type.h`, `ast_type.h`, `val_type.h`, `space_type.h`, `id_type.h`, and `set_type.h`. It uses union sets/maps, affine schedule expressions, AST loop types, multi values, ids, sets, spaces, and printers.

## Integration Points
This header is the detailed manipulation layer for schedules declared in `schedule.h`. AST generation options connect schedule bands to loop generation. Union-map and union-set APIs supply filters, expansions, guards, and schedule relations.

## Risks
Many functions are valid only for specific node types, so callers must check `isl_schedule_node_get_type` before using band/context/domain-specific accessors. Tree navigation can fail at roots or leaves. Tiling and band transforms require size vectors matching band members. Cut/delete/graft/order operations can change tree anchoring and domain coverage.

## Test/Build Signals
Tests should cover node navigation boundaries, type-specific getters, band split/tile/scale/shift, loop type and coincidence settings, insertion of all node kinds, graft/order operations, schedule extraction after rewrites, and print/to-string round trips.
