# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_node_private.h

## Purpose

`isl_schedule_node_private.h` defines the private representation of `isl_schedule_node`, the cursor object used to refer to a specific position inside an `isl_schedule` tree. It also declares internal helpers for allocation, grafting, subtree access, domain transformations, expansion insertion, and extension insertion.

The key design point is that a node is not just a pointer to an `isl_schedule_tree`: the same tree object may appear in multiple locations, so a node records the full ancestor path and child positions needed to identify one concrete location.

## Important APIs/Data Structures

- `struct isl_schedule_node` contains:
  - `int ref` for manual reference counting.
  - `isl_schedule *schedule`, the complete schedule being navigated.
  - `isl_schedule_tree_list *ancestors`, ordered from root to parent.
  - `int *child_pos`, parallel to `ancestors`, recording the child index followed at each level.
  - `isl_schedule_tree *tree`, the subtree at the current location.
- `isl_schedule_node_alloc(schedule, tree, ancestors, child_pos)` constructs a node with an explicit path.
- `isl_schedule_node_graft_tree(pos, tree)` replaces the current subtree and updates ancestors/root consistency.
- `isl_schedule_node_get_tree(node)` returns the current subtree.
- `isl_schedule_node_pullback_union_pw_multi_aff(node, upma)` applies an iteration-domain pullback to the node.
- `isl_schedule_node_expand(node, contraction, domain, tree)` expands leaves by inserting an expansion-derived tree.
- `isl_schedule_node_gist(node, context)`, `isl_schedule_node_domain_intersect_domain(node, domain)`, and `isl_schedule_node_domain_gist_params(node, context)` simplify or restrict domains.
- `isl_schedule_node_insert_expansion` and `isl_schedule_node_insert_extension` add structural nodes around the current position.

## Control Flow

The private node model supports a consistent edit cycle:

1. A node is allocated with a schedule root or descendant path.
2. Navigation updates `tree`, `ancestors`, and `child_pos` together.
3. Mutating APIs copy or replace the current `tree`.
4. `isl_schedule_node_graft_tree` reattaches the replacement into the parent chain.
5. The root schedule is updated so the cursor and complete schedule remain consistent.

Because leaves may be implicit in `isl_schedule`, the cursor can point at the schedule's shared `leaf` object even when there is no explicit child in the tree.

## Dependencies

- Includes public `<isl/schedule_node.h>`.
- Includes internal `isl_schedule_band.h` and `isl_schedule_tree.h`.
- Uses the private `isl_schedule` type declared by `isl_schedule_private.h` through pointers.
- Relies on ISL list types and ownership annotations generated/defined elsewhere.

## Integration Points

- `isl_schedule_node.c` implements the struct lifecycle, navigation, edits, traversal, and transformations declared here.
- `isl_schedule_tree.c` supplies the subtree operations used by grafting and insertion.
- Public schedule-node APIs are backed by this private path representation.
- Schedule-level operations can obtain root nodes and then use these cursor operations to rewrite nested trees.

## Risks

- The path invariant is fragile: `ancestors` and `child_pos` must have the same logical length, and each child position must identify the next tree in the path.
- A raw `isl_schedule_tree *tree` does not uniquely identify a schedule position, so code must not infer location from tree pointer identity alone.
- Reference ownership is manual. Allocation and error paths must free schedule, tree, ancestor list, and child position storage consistently.
- Grafting must update both ancestors and the schedule root; otherwise later navigation can observe stale parent chains.
- The include guard spells `SCHEDLUE`, matching the file but misspelled; changing it could affect duplicate-include behavior if another file depends on the existing macro.

## Test/Build Signals

- Build failures would appear quickly if the private struct layout diverges from `isl_schedule_node.c`.
- Navigation tests should cover root, explicit children, implicit leaf children, sibling movement, and ancestor movement.
- Mutation tests should verify that grafting a subtree changes the full schedule root and leaves the cursor at the expected logical position.
- Transformation tests should exercise expansion, extension, pullback, gist, and domain restriction through public schedule-node APIs.
