# Research: sources/llvm-project/polly/lib/External/isl/isl_dim_map.c

## Purpose

`isl_dim_map.c` implements a compact mapping from destination constraint positions to source constraint positions, with optional sign changes. It is used to copy equalities, inequalities, and div definitions from one basic map/set into another while reordering, dropping, inserting, or negating dimensions.

## Important APIs and Data Structures

- `struct isl_dim_map_entry` stores a source `pos` and multiplier sign `sgn`.
- `struct isl_dim_map` stores `len` and a flexible entry array where entry zero maps the constant term.
- Allocation/lifetime: `isl_dim_map_alloc()` and `isl_dim_map_free()`.
- Mapping builders: `isl_dim_map_range()`, `isl_dim_map_dim_range()`, `isl_dim_map_dim()`, `isl_dim_map_div()`, `isl_dim_map_extend()`, and `isl_dim_map_from_reordering()`.
- Constraint copying APIs: `isl_basic_map_add_constraints_dim_map()` and `isl_basic_set_add_constraints_dim_map()`.
- Debug helper: `isl_dim_map_dump()`.

## Control Flow

Callers allocate a map for the destination length, then fill entries with explicit ranges, dimensions from a space, divs from a basic map, or a reordering. Constraint copying allocates matching equalities, inequalities, and divs in the destination and copies each coefficient through `copy_constraint_dim_map()` or `copy_div_dim_map()`, zeroing unmapped entries and negating entries with negative signs. On success the dimension map and source object are consumed; on error all owned inputs are freed.

## Dependencies

This file depends on private map and space structures, public map/space APIs, `isl_dim_map.h`, and `isl_reordering`. It uses basic-map offset helpers, allocation macros, and `isl_int` copy/negation primitives.

## Integration Points

Dimension maps are a low-level utility for transformations that rebuild constraints in a different dimensional layout, including reordering expansion, wrapping/unwrapping, product transformations, and div alignment paths elsewhere in ISL.

## Risks

The map stores positions with an implicit `+1` offset for the constant term; off-by-one mistakes directly corrupt constraints. Unfilled entries have sign zero and silently produce zero coefficients, which is useful for dropping dimensions but dangerous if a caller forgets to map a required dimension. `isl_dim_map_extend()` assumes the original length and appended div offsets match the destination object.

## Test and Build Signals

Build signals include successful use from modules that include `isl_dim_map.h`. Runtime signals include correct constraint copying under dimension reorder/drop/negation, div definitions copied with constant terms preserved, clean error ownership, and no coefficient corruption when source and destination spaces include parameters, in/out dimensions, set dimensions, and local divs.
