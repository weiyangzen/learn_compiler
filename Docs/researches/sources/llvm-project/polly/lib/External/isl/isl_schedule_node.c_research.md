# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_node.c

## Purpose

`isl_schedule_node.c` implements the schedule-node cursor API. A schedule node points at one position in a complete schedule tree and provides navigation, queries, traversal, localized edits, structural rewrites, domain/schedule extraction, grouping, grafting, ordering, expansion, pullback, parameter alignment, reset-user handling, and printing.

The file is the high-level editing layer over `isl_schedule_tree.c`: it turns subtree operations into full-schedule mutations by maintaining ancestor paths and updating the schedule root after every graft.

## Important APIs/Data Structures

- `isl_schedule_node_alloc`, `copy`, `dup`, `cow`, and `free` implement the private node lifecycle.
- Navigation/query APIs include:
  - `isl_schedule_node_get_type`
  - `get_parent_type`
  - `get_tree`
  - `get_schedule`
  - `is_equal`
  - `get_schedule_depth`
  - `get_tree_depth`
  - `has_parent`
  - `get_child_position`
  - sibling and child navigation helpers.
- Domain/schedule APIs include:
  - `isl_schedule_node_get_prefix_schedule_multi_union_pw_aff`
  - `isl_schedule_node_get_prefix_schedule_union_pw_multi_aff`
  - `isl_schedule_node_get_prefix_schedule_union_map`
  - `isl_schedule_node_get_prefix_schedule_relation`
  - `isl_schedule_node_get_domain`
  - `isl_schedule_node_get_universe_domain`
  - `isl_schedule_node_get_subtree_schedule_union_map`
- Traversal APIs include:
  - `isl_schedule_node_foreach_descendant_top_down`
  - `isl_schedule_node_every_descendant`
  - `isl_schedule_node_map_descendant_bottom_up`
  - `isl_schedule_node_foreach_ancestor_top_down`
- Band APIs wrap tree-level operations and enforce cursor-level restrictions, including anchored-subtree checks for scale, shift, mod, tile, sink, and insertion.
- Structural edit APIs include:
  - `isl_schedule_node_graft_tree`
  - `insert_partial_schedule`, `insert_context`, `insert_expansion`, `insert_extension`, `insert_filter`, `insert_guard`, `insert_mark`
  - `insert_sequence`, `insert_set`
  - `cut`, `delete`, sequence splicing, graft before/after, and order before/after.
- Advanced transformations include grouping, gist, domain intersection, domain parameter gist, subtree expansion/contraction extraction, pullback, and schedule expansion.

## Control Flow

Cursor navigation maintains a path invariant:

1. The node stores the full schedule, current subtree, ancestor list, and child positions.
2. Moving down appends the current tree to ancestors and records the selected child position.
3. Moving up replaces the current tree with the selected ancestor and drops path suffixes.
4. Implicit leaves are represented by the schedule's canonical leaf when a tree has no explicit children.

Mutation flow is centered on grafting:

1. Copy or construct a replacement subtree.
2. Assign it to `node->tree`.
3. `update_ancestors` walks from the current parent back to the root, replacing the relevant child at each level.
4. The schedule root is replaced with the rebuilt root.
5. If the cursor originally pointed at a leaf, it is reset to the schedule's canonical leaf.

Prefix/domain extraction uses `collect_filter_prefix`:

1. Ancestors are traversed from inner to outer.
2. Domain, filter, and band nodes initialize or refine collected domain and prefix state.
3. Expansion nodes restart collection in contracted space and combine results through expansion/contraction maps.
4. Extension nodes are only accepted in limited cases, such as universe-domain collection without prefix or when filtered out.
5. Results are returned as union sets, union maps, or piecewise affine schedules.

Traversal uses a shared depth-first engine:

1. `traverse` records the starting depth.
2. Enter callbacks descend to the first relevant node.
3. Leave callbacks apply preorder/no-op or postorder transformation behavior.
4. Sibling and parent movement continue until the original subtree has been covered.

Advanced restructuring uses the same primitives:

1. Grouping introduces an expansion node and rewrites ancestors to refer to group instances.
2. Grafting before/after converts a domain-root graft to an extension when necessary, creates filters, and combines original and graft trees in a sequence.
3. Ordering splits the domain reaching a node into filtered subsets and introduces or splices sequence nodes.
4. Expansion plugs a prepared expansion tree into all leaves, optionally preserving unexpanded leftover domains with a set node.

## Dependencies

- Public ISL headers: `<isl/id.h>`, `<isl/val.h>`, `<isl/space.h>`, and `<isl/set.h>`.
- Internal headers: `isl_schedule_band.h`, `isl_schedule_private.h`, and `isl_schedule_node_private.h`.
- Delegates most payload mutation to `isl_schedule_tree.c` and band schedule arithmetic to `isl_schedule_band`.
- Uses ISL set/map/aff types extensively: `isl_union_set`, `isl_set`, `isl_union_map`, `isl_multi_union_pw_aff`, `isl_union_pw_multi_aff`, `isl_multi_val`, `isl_multi_aff`, `isl_space`, and `isl_id`.
- Uses `isl_printer` for node stringification and dump support.

## Integration Points

- Public schedule-node APIs are implemented here and operate on the private node layout declared in `isl_schedule_node_private.h`.
- Schedule-root consistency depends on `isl_schedule_set_root` from `isl_schedule_private.h`.
- Tree-local operations are delegated to `isl_schedule_tree.c`, then installed through `isl_schedule_node_graft_tree`.
- Parsed schedules from `isl_schedule_read.c` become editable through this cursor layer.
- AST-generation behavior is influenced by band options exposed and modified here.
- Schedule construction and optimization code can use grouping, tiling, ordering, and grafting to reshape schedules without directly editing tree internals.

## Risks

- Ancestor and child-position arrays must remain synchronized across every navigation and graft operation.
- The same `isl_schedule_tree` pointer may appear in multiple positions, so equality and ancestry rely on schedule identity plus child-position paths.
- Many edit operations are illegal at the root or directly under set/sequence nodes because those children have structural filter semantics.
- Anchored subtrees block transformations that would change the meaning of references to outer band dimensions.
- Extension nodes are only supported in specific query/transformation paths. Prefix schedule and subtree schedule operations can reject them.
- Grouping and grafting perform complex domain/space rewrites; parameter alignment, disjointness checks, and universe/domain distinctions are common failure points.
- Traversal callbacks that return a node at a different logical position can create invalid iteration behavior or infinite loops, as documented by the bottom-up map API.
- Manual ownership is dense. Error labels must free both the consumed node and any maps/sets/trees still owned locally.

## Test/Build Signals

- Navigation tests should cover root, parent, grandparent, child, grandchild, sibling, shared ancestor, and ancestor child position.
- Graft/edit tests should assert that the full schedule root changes and that returned cursors still point to the expected location.
- Prefix/domain tests should cover combinations of domain, filter, band, expansion, and extension ancestors.
- Band transformation tests should verify anchored-subtree rejection and successful scale, scale down, mod, shift, tile, split, and sink behavior.
- Structural rewrite tests should cover insertions, deletion, cut, sequence splicing, sequence/set insertion, order before/after, graft before/after, and grouping.
- Gist, pullback, align-params, reset-user, expansion, and domain-intersection tests should include both simple and nested trees.
- Printing tests should validate `isl_schedule_node_to_str` and marked-node output through `isl_printer_print_schedule_node`.
