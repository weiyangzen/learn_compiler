# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_tree.c

## Purpose

`isl_schedule_tree.c` implements the core tree representation for ISL schedules. It owns allocation, reference counting, copy-on-write, constructors for each schedule node type, child management, node-specific getters/setters, subtree schedule extraction, band transformations, parameter alignment, pullback, reset-user behavior, and YAML-style printing.

This file is the structural layer beneath `isl_schedule_node.c`: tree functions operate on subtrees, while schedule nodes add cursor position and full-schedule consistency.

## Important APIs/Data Structures

- `isl_schedule_tree` instances have a node `type`, a context pointer, type-specific payload, optional `children`, a reference count, and an `anchored` flag.
- Constructors include:
  - `isl_schedule_tree_leaf`
  - `isl_schedule_tree_from_band`
  - `isl_schedule_tree_from_context`
  - `isl_schedule_tree_from_domain`
  - `isl_schedule_tree_from_expansion`
  - `isl_schedule_tree_from_extension`
  - `isl_schedule_tree_from_filter`
  - `isl_schedule_tree_from_guard`
  - `isl_schedule_tree_from_mark`
  - `isl_schedule_tree_from_children`
- Lifetime helpers: `isl_schedule_tree_dup`, `isl_schedule_tree_cow`, `isl_schedule_tree_copy`, and `isl_schedule_tree_free`.
- Child APIs: `has_children`, `n_children`, `get_child`, `child`, `reset_children`, `drop_child`, `replace_child`, and `set_children`.
- Insertion wrappers create a new root node above an existing subtree, such as `isl_schedule_tree_insert_band`, `insert_filter`, `insert_expansion`, and `insert_mark`.
- Band APIs expose member count, coincident/permutable flags, partial schedule, AST loop types, AST build options, isolate options, scaling, shifting, tiling, and splitting.
- Subtree schedule APIs include `isl_schedule_tree_first_schedule_descendant` and `isl_schedule_tree_get_subtree_schedule_union_map`.

## Control Flow

Most tree edits follow a copy-on-write pattern:

1. Validate the node type and input ownership.
2. Call `isl_schedule_tree_cow` before modifying a shared tree.
3. Replace the relevant payload or child.
4. Recompute anchoredness when child structure or band AST options can affect it.
5. Return the updated tree or free all consumed inputs on error.

Subtree schedule extraction has a separate recursive flow:

1. `isl_schedule_tree_first_schedule_descendant` skips context, guard, mark, and zero-dimensional bands until it reaches schedule/domain information or a leaf.
2. `initial_domain` derives an initial universe domain from the first meaningful node.
3. `subtree_schedule_extend` extends an outer schedule map through band, domain, filter, expansion, set, or sequence nodes.
4. Set/sequence handling creates component dimensions when needed and pads shorter child schedules so all union-map pieces have compatible range dimensions.

Band transformation flow is localized:

1. Validate that the root is a band.
2. Copy-on-write the tree.
3. Delegate schedule arithmetic to `isl_schedule_band`.
4. For tiling/splitting, duplicate the band node and attach the derived child band below the transformed outer band.

## Dependencies

- Public ISL headers: `<isl/id.h>`, `<isl/val.h>`, `<isl/space.h>`, and `<isl/map.h>`.
- Internal headers: `isl_schedule_band.h` and `isl_schedule_private.h`.
- Uses generated list support from `isl_list_templ.h` and `isl_list_templ.c`.
- Depends heavily on ISL objects such as `isl_set`, `isl_union_set`, `isl_union_map`, `isl_multi_union_pw_aff`, `isl_union_pw_multi_aff`, `isl_multi_val`, `isl_multi_aff`, `isl_id`, and `isl_printer`.
- Uses schedule options such as `isl_options_get_schedule_separate_components`.

## Integration Points

- `isl_schedule_read.c` builds trees using the constructors and insertion helpers in this file.
- `isl_schedule_node.c` delegates most node-local payload operations to this file and then grafts updated trees into full schedules.
- `isl_schedule_private.h` stores the root and canonical leaf as `isl_schedule_tree` objects.
- Printing functions here are used for schedule and schedule-node textual output.
- AST generation behavior depends on band options, coincident flags, loop types, and isolate options maintained here.

## Risks

- The implicit-leaf convention is subtle: a tree without explicit children still behaves as having a leaf child at the schedule-node layer.
- Anchoredness must stay correct. Context, extension, and guard nodes are anchored; bands can become anchored through AST build options; parent flags must reflect children.
- Set and sequence nodes are expected to contain filter children in valid trees. Replacing children without preserving that convention can break schedule semantics.
- Subtree schedule extraction rejects extension nodes, so callers must either avoid them or use APIs that handle extensions specially.
- Range-dimension padding for set/sequence schedule maps is easy to regress because each child may produce different schedule dimensionality.
- Many functions assume the root node type matches the operation. Incorrect callers receive ISL errors and consumed inputs are freed.
- Copy-on-write and manual ownership make error paths high risk, especially when replacing children or transforming duplicated band trees.

## Test/Build Signals

- Unit tests should cover construction/free/copy-on-write for every node type.
- Tree equality tests should compare payload equality and child order.
- Child management tests should cover replacing a single explicit child with a leaf, dropping children, and replacing implicit leaves with explicit children.
- Schedule-map tests should cover bands, filters, domains, expansions, sets, sequences, zero-dimensional bands, and variable child range dimensions.
- Band transformation tests should validate scale, scale down, mod, shift, tile, split, AST options, and isolate option propagation.
- Printing/round-trip tests with `isl_schedule_read.c` are strong integration signals.
- Memory-checking builds are important because almost every function consumes ownership on success or failure.
