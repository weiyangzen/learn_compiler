# Research: sources/llvm-project/polly/lib/External/isl/isl_schedule_constraints.h

## Purpose

`isl_schedule_constraints.h` is a small internal header for manipulating schedule constraint collections in ISL. It defines the internal edge categories used by schedule construction and declares helper APIs for retrieving, adding, counting, and parameter-aligning constraints.

The file is not an implementation unit. Its value is in establishing the stable internal vocabulary for the kinds of dependence-like relations a scheduler consumes.

## Important APIs/Data Structures

- `enum isl_edge_type` classifies relations stored in an `isl_schedule_constraints` object:
  - `isl_edge_validity` is the first edge type and represents hard ordering constraints.
  - `isl_edge_coincidence` marks constraints relevant to coincident/parallel dimensions.
  - `isl_edge_condition` and `isl_edge_conditional_validity` describe conditional constraints.
  - `isl_edge_proximity` represents soft/locality-oriented scheduling goals.
  - `isl_edge_local` is outside the `isl_edge_first` to `isl_edge_last` scheduling range and is likely used for derived/local internal relations.
- `isl_schedule_constraints_align_params(sc)` returns a parameter-aligned constraints object.
- `isl_schedule_constraints_get(sc, type)` extracts the `isl_union_map` for a given edge type.
- `isl_schedule_constraints_add(sc, type, c)` adds an `isl_union_map` constraint to the selected edge bucket.
- `isl_schedule_constraints_n_basic_map(sc)` and `isl_schedule_constraints_n_map(sc)` expose coarse size/count signals for the constraint collection.

## Control Flow

This header has no runtime control flow, but it shapes call flow in the scheduler:

1. A caller creates or receives an `isl_schedule_constraints`.
2. Constraint relations are added with `isl_schedule_constraints_add`.
3. Consumers request a specific relation class with `isl_schedule_constraints_get`.
4. Before combining constraints from different sources, callers can normalize parameters through `isl_schedule_constraints_align_params`.
5. Count helpers provide cheap diagnostics or sizing information.

## Dependencies

- Includes public `<isl/schedule.h>` for the opaque `isl_schedule_constraints`, `isl_union_map`, and ownership annotations.
- Depends on ISL ownership conventions such as `__isl_take`, `__isl_give`, and `__isl_keep`.
- The enum values are consumed by implementation files outside this header; this file itself does not include the concrete constraints layout.

## Integration Points

- Scheduling code uses `enum isl_edge_type` to index or select the relevant relation bucket inside schedule constraints.
- Public schedule construction APIs expose `isl_schedule_constraints`, while this header adds internal operations unavailable from the main public header.
- The `isl_edge_first` and `isl_edge_last` aliases define iteration bounds for the externally meaningful edge classes.

## Risks

- The enum numeric order is significant. Code that iterates from `isl_edge_first` to `isl_edge_last` will exclude `isl_edge_local`, so adding new values requires care.
- The header does not document the semantic difference between `condition`, `conditional_validity`, and `local`; callers must rely on scheduler conventions.
- Ownership contracts are strict. Passing a consumed `isl_union_map` to `isl_schedule_constraints_add` transfers ownership, while `get` returns a new object.
- Parameter alignment is exposed as a separate call, so callers that combine constraints without alignment can create space mismatches.

## Test/Build Signals

- Build coverage should catch enum/API signature drift because implementation files and callers include this header.
- Useful behavioral tests would exercise adding and retrieving each edge type, especially the boundary between `isl_edge_last` and `isl_edge_local`.
- Parameter-space tests should verify `isl_schedule_constraints_align_params` before and after adding relations with different parameter orders.
- Count helper behavior should be validated with empty constraints, single-map constraints, and constraints containing multiple basic maps.
