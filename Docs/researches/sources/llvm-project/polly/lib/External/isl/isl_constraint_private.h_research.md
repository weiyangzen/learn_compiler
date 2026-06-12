# Research: sources/llvm-project/polly/lib/External/isl/isl_constraint_private.h

## Purpose

`isl_constraint_private.h` exposes the internal representation and selected private helpers for isl constraints. It lets implementation files inspect coefficient vectors and local spaces directly while keeping the public header smaller.

## Important APIs/Data Structures

- `struct isl_constraint` contains `ref`, `eq`, `isl_local_space *ls`, and `isl_vec *v`.
- The header instantiates `isl_constraint_list` declarations through `isl_list_templ.h`.
- Private helpers include `isl_basic_set_constraint()`, raw `isl_int` constant/coefficient getters, and `isl_constraint_is_div_equality()`.

## Control Flow

The header has no runtime control flow. It defines storage layout and private function prototypes used by files that need direct access to constraint internals.

## Dependencies

It includes public constraint, local-space, and vector headers. It depends on the list template infrastructure and isl ownership annotations.

## Integration Points

`isl_constraint.c` implements the struct operations declared here. `isl_coalesce.c` includes this header for div-equality checks during div normalization, and other internal isl files can use raw coefficient access without going through public value objects.

## Risks

Direct exposure of `v` and `ls` means internal users can violate normalization, ownership, or copy-on-write expectations. Any layout change must be synchronized with all files including the private header and with list template instantiation.

## Test/Build Signals

Build signals include all internal constraint users compiling against the struct layout and list declarations. Runtime signals are indirect: constraint lifecycle tests, coalescing div-normalization tests, and APIs that enumerate raw constraints should remain stable.
