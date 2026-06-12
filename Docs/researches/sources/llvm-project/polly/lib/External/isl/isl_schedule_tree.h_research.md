# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_tree.h

## Purpose

`isl_schedule_tree.h` declares isl's internal schedule tree representation and the operations used to build, inspect, mutate, transform, and print schedule subtrees. The schedule tree is the structural result consumed by schedule-node APIs and code generation paths: it represents domains, bands, filters, contexts, guards, marks, expansion/extension nodes, sequence/set children, and leaf nodes.

## Important APIs and Data Structures

The central data structure is `struct isl_schedule_tree`. It stores reference count, context, anchoring status, node type, a union payload selected by `enum isl_schedule_node_type`, and an `isl_schedule_tree_list *children`. Payload variants include:

- `isl_schedule_band *band` for band nodes and partial schedules.
- `isl_set *context` for parameter and outer-dimension constraints.
- `isl_union_set *domain` for scheduled statement instances.
- `isl_union_pw_multi_aff *contraction` and `isl_union_map *expansion` for expansion nodes.
- `isl_union_map *extension` for extension nodes.
- `isl_union_set *filter` for subtree filters.
- `isl_set *guard` for AST guard constraints.
- `isl_id *mark` for mark nodes.

Construction APIs include `isl_schedule_tree_leaf`, `isl_schedule_tree_from_band`, `isl_schedule_tree_from_context`, `isl_schedule_tree_from_domain`, `isl_schedule_tree_from_expansion`, `isl_schedule_tree_from_extension`, `isl_schedule_tree_from_filter`, `isl_schedule_tree_from_guard`, `isl_schedule_tree_from_children`, `isl_schedule_tree_sequence_pair`, and `isl_schedule_tree_set_pair`.

Mutation and insertion APIs include `isl_schedule_tree_insert_band`, `isl_schedule_tree_insert_context`, `isl_schedule_tree_insert_domain`, `isl_schedule_tree_insert_expansion`, `isl_schedule_tree_insert_extension`, `isl_schedule_tree_insert_filter`, `isl_schedule_tree_children_insert_filter`, `isl_schedule_tree_insert_guard`, `isl_schedule_tree_insert_mark`, child replacement/drop/reset/splice helpers, and `isl_schedule_tree_append_to_leaves`.

Band-specific APIs expose partial schedules, loop types, isolate options, AST build options, coincidence flags, permutability, scaling, tiling, shifting, splitting, modular transforms, and domain intersection.

## Control Flow

This header does not implement control flow, but the declared API implies a persistent tree-building pattern. Callers create a typed node, attach children or insert a node above an existing subtree, then use copy-on-write style update functions that take ownership with `__isl_take` and return a new `__isl_give` pointer. Traversal proceeds through `isl_schedule_tree_n_children`, `isl_schedule_tree_get_child`, `isl_schedule_tree_child`, and subtree schedule extraction helpers.

Band transformations follow a layered flow: extract or set the band partial schedule, adjust member metadata such as coincidence/permutability/loop types, then transform the band with scale, tile, split, shift, mod, or gist operations. Tree-level transformations such as parameter alignment and pullback apply to the entire subtree.

## Dependencies

The header depends on public isl schedule, set, union-set, and schedule-band interfaces:

- `<isl_schedule_band.h>`
- `<isl/schedule.h>`
- `<isl/set.h>`
- `<isl/union_set.h>`

It also relies on `enum isl_schedule_node_type`, AST loop types, isl ownership annotations, list declarations through `ISL_DECLARE_LIST(schedule_tree)`, and printer support through `isl_printer`.

## Integration Points

Schedule construction code inserts bands, filters, sequence/set nodes, and domains through higher-level `isl_schedule_node_*` APIs whose backing representation is this tree type. The scheduler files in this work item eventually produce schedule nodes/bands that map onto this schedule-tree abstraction. AST generation and schedule printing integrate through guard/context/band AST option APIs and `isl_printer_print_schedule_tree`.

Expansion, extension, contraction, and anchoring state integrate with transformations that depend on a node's position in the tree. The `anchored` flag is a critical integration point because some schedule-tree transformations are only valid for subtrees independent of their outer position.

## Risks

The main risk is ownership and payload-type correctness. Most APIs use isl's `__isl_take`, `__isl_give`, and `__isl_keep` ownership convention; incorrect callers can leak or double-free payloads. Accessors assume that the tree type matches the requested payload, so misuse can read invalid union members.

Anchoring is another risk. Moving or rewriting a subtree that depends on its position can change semantics. Band transformations also need to preserve dimensional consistency between partial schedules, coincident metadata, AST options, and child filters.

The include guard is spelled `ISL_SCHEDLUE_TREE_H`, matching the file but containing a typo. It is harmless if consistently used, but it is a fragile interface detail.

## Test and Build Signals

This header is a compile-time contract. Build failures would surface as type mismatches, missing declarations, or ownership-annotation inconsistencies in users of schedule-tree APIs. Behavioral signals are indirect: scheduler tests, schedule printing tests, AST generation tests, and band-transformation tests should fail if tree construction or metadata propagation is wrong.
