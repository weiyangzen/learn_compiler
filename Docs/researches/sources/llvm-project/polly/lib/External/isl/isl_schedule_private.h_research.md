# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_private.h

## Purpose

`isl_schedule_private.h` defines the private representation of a complete ISL schedule. The schedule is a reference-counted wrapper around a root `isl_schedule_tree` plus a shared leaf object used by schedule-node cursors for implicit leaves.

This header forms the bridge between the public opaque `isl_schedule` API and the tree/node internals that manipulate schedule structure.

## Important APIs/Data Structures

- `struct isl_schedule` contains:
  - `int ref` for manual reference counting.
  - `isl_schedule_tree *root`, the root of the concrete schedule tree.
  - `isl_schedule_tree *leaf`, a canonical leaf used by schedule nodes to represent implicit leaf positions.
- `isl_schedule_from_schedule_tree(ctx, tree)` builds a complete schedule from a root tree.
- `isl_schedule_set_root(schedule, tree)` replaces the schedule root, typically after node grafting.
- `isl_schedule_get_space(schedule)` returns the schedule parameter/domain space.
- `isl_schedule_get_domain(schedule)` extracts the schedule domain.
- `isl_schedule_peek_leaf(schedule)` returns the canonical leaf without transferring ownership.

## Control Flow

The schedule object is the owner of the top-level tree:

1. A root `isl_schedule_tree` is produced by construction, parsing, or transformation.
2. `isl_schedule_from_schedule_tree` wraps it and initializes a shared leaf.
3. Node cursors navigate into `root`, using `leaf` for implicit leaf children.
4. When a cursor rewrites a subtree, `isl_schedule_set_root` installs the updated root.
5. Queries such as space and domain derive information from the current root.

## Dependencies

- Includes `<isl/aff.h>` and `<isl/schedule.h>` for public ISL types.
- Includes internal `isl_schedule_tree.h` for the concrete tree representation.
- Relies on the same ISL reference-counting and ownership annotation conventions as the rest of the library.

## Integration Points

- `isl_schedule_node.c` stores an `isl_schedule *` in every node cursor and calls `isl_schedule_set_root` after grafting.
- `isl_schedule_read.c` constructs schedules from parsed trees with `isl_schedule_from_schedule_tree`.
- `isl_schedule_tree.c` supplies the root tree operations and constructors used to build the schedule.
- Public schedule APIs likely expose schedule creation, copying, freeing, and root-node access using this private layout.

## Risks

- The shared `leaf` must not be inserted as a normal child in a tree. The comment states it is for cursor representation only.
- Any root replacement must preserve compatibility with the schedule's parameter/domain space expectations.
- Since `leaf` can be returned as a borrowed pointer through `peek`, callers must not free or mutate it without taking a copy.
- Reference counting errors at the schedule level can leak or prematurely free the entire tree.
- The include guard uses the same `SCHEDLUE` misspelling pattern as the node private header.

## Test/Build Signals

- Parser tests that call `isl_schedule_read_from_file` indirectly validate construction from schedule trees.
- Node editing tests validate `isl_schedule_set_root` because subtree grafts need the schedule root to reflect edits.
- Domain and space query tests should cover schedules rooted at domain nodes, extension nodes, and trees with implicit leaves.
- Memory/debug builds are important because schedule ownership spans root tree, canonical leaf, and many cursors.
