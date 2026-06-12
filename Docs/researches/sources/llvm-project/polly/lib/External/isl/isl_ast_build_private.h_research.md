# Research: sources/llvm-project/polly/lib/External/isl/isl_ast_build_private.h

## Purpose

`isl_ast_build_private.h` defines the private `struct isl_ast_build` layout and declares the internal APIs used by isl AST-generation files. It documents the semantic model of an AST build context: internal schedule domain, emitted loop depth, outer loop positions, generated and pending constraints, iterator ids, fixed values, strides, schedule mappings, callbacks, executed schedules, schedule-tree band metadata, and isolated domains.

This header is the shared contract for code that mutates or consults AST-generation state. Its comments describe the invariants that `isl_ast_build.c`, `isl_ast_build_expr.c`, and neighboring AST builders rely on.

## Important APIs/Data Structures

- `struct isl_ast_build` contains:
  - `ref`, `outer_pos`, and `depth` for lifetime and current schedule position.
  - `iterators` for generated and future loop ids.
  - `domain`, `generated`, and `pending` for current context constraints, constraints already enforced, and constraints still to guard.
  - `values` and `value` for fixed loop-iterator values and current-depth single-valued information.
  - `strides` and `offsets` for strided loops.
  - `schedule_map` and `internal2input` for internal-to-external and internal-to-original schedule relations.
  - `options` for loop-generation options on flat schedule-map input.
  - Callback fields for domain nodes, for nodes, mark nodes, and leaf creation.
  - `executed` for callback-visible inverse schedule information.
  - `node`, `n`, `loop_type`, and `isolated` for schedule-tree band handling.
- Declared state-management functions include allocation/copy-on-write helpers, parameter alignment, depth changes, dimension insertion, scaling, product extension, loop-bound updates, stride detection, and executed-schedule updates.
- Declared query functions expose domain/generated/pending sets, spaces, iterator ids, schedule maps, affine values, schedule nodes, isolated sets, loop types, option domains, separation classes, and stride data.
- Declared simplification functions provide gist/specialization for sets, maps, affines, piecewise affines, and piecewise multi-affines under the build context.
- Declared elimination helpers remove inner dimensions and divs that are not valid for current-depth guard/bound generation.

## Control Flow

The header itself has no runtime control flow, but it defines the intended AST-generation state lifecycle. A build starts with a context domain, then code generation enters schedule spaces with `isl_ast_build_product`, advances dimensions with `isl_ast_build_increase_depth`, applies loop bounds and stride information, and uses `generated`/`pending` to decide which guards still need to be emitted.

Expression and node generation call the simplification helpers while constructing guards, bounds, calls, and accesses. These helpers substitute fixed values from `values`, gist objects against `domain`, and eliminate inner or current-dependent divs when producing conditions for the current loop depth.

When generation is schedule-tree based, `node`, `loop_type`, and `isolated` guide loop forms and isolation behavior. When generation is flat-schedule based, `options` carries loop-generation requests and separation classes. The callback fields let user code customize leaves and wrap or inspect emitted domain, loop, and mark nodes.

## Dependencies

- Includes public isl headers for affine, AST, AST build, set, list, and schedule-node types: `<isl/aff.h>`, `<isl/ast.h>`, `<isl/ast_build.h>`, `<isl/set.h>`, `<isl/list.h>`, and `<isl/schedule_node.h>`.
- Depends on isl ownership annotations and object reference-counting conventions.
- Provides declarations implemented primarily in `isl_ast_build.c`, with expression-facing consumers in `isl_ast_build_expr.c` and neighboring AST node-generation files.

## Integration Points

- `isl_ast_build.c` implements the structure lifecycle and most declarations in this header.
- `isl_ast_build_expr.c` uses the domain, generated constraints, non-negativity, schedule-map, iterator-id, and gist APIs to construct simplified expressions.
- Schedule-tree AST generation integrates through `isl_ast_build_set_schedule_node`, `isl_ast_build_get_loop_type`, isolate extraction, and separation-class queries.
- Public `isl/ast_build.h` APIs likely wrap or call into these private routines while preserving the opaque public type.
- Callback consumers depend on `executed`, schedule-space mapping, and callback fields to observe or customize generated AST nodes.

## Risks

- The structure fields are public to private compilation units, so invariant drift is easy: direct field access can bypass copy-on-write, cache invalidation, or ownership rules.
- `domain`, `generated`, and `pending` have subtle subset/superset relationships. Confusing them can emit missing guards or redundant/incorrect constraints.
- `values`, `value`, `schedule_map`, and `internal2input` encode different schedule-space mappings. Mixing internal, external, and original-input spaces is a high-risk source of wrong code generation.
- `schedule_map` is cached and must be invalidated when relevant build state changes.
- Schedule-tree fields and flat option fields are mutually contextual: `options` is ignored for schedule trees, while `loop_type` is `NULL` without a schedule node.
- Callback function pointers carry user data and ownership contracts; incorrect callback wrapping can leak nodes or return invalid objects.

## Test/Build Signals

- Any private-header change should trigger a full rebuild of isl AST-generation objects because structure layout and prototypes are shared internally.
- Tests should exercise both flat schedule-map and schedule-tree AST generation because they use different fields for loop options.
- State-transition tests should cover product nesting, inserted dimensions, scale-down after stride detection, fixed-value loop elimination, and callback schedule queries.
- Guard-generation tests should verify `pending` and `generated` behavior after loop bounds and explicit guards.
- Memory/ownership checking is especially useful for this header's API surface because many functions consume inputs and return owned outputs.
