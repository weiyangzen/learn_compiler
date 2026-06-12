# Research: sources/llvm-project/polly/lib/External/isl/isl_dim_map.h

## Purpose

`isl_dim_map.h` declares the private dimension-map utility used to copy constraints between ISL basic maps/sets with a caller-defined coefficient mapping.

## Important APIs and Data Structures

- Opaque type: `isl_dim_map`.
- Allocation/lifetime declarations: `isl_dim_map_alloc()` and `isl_dim_map_free()`.
- Mapping declarations: `isl_dim_map_range()`, `isl_dim_map_dim_range()`, `isl_dim_map_dim()`, `isl_dim_map_div()`, `isl_dim_map_extend()`, and `isl_dim_map_from_reordering()`.
- Constraint-copy declarations: `isl_basic_map_add_constraints_dim_map()` and `isl_basic_set_add_constraints_dim_map()`.
- Uses `isl_ctx`, `isl_space`, `isl_map`, `isl_basic_map`, `isl_basic_set`, and `isl_reordering`.

## Control Flow

The header only declares the contract. Callers create an `isl_dim_map`, populate it with source-to-destination relationships, and pass ownership to the add-constraints function that consumes both the source and the map.

## Dependencies

It depends on public context, space, and map headers plus the private reordering type. It also exposes ownership annotations used by ISL's generated API style.

## Integration Points

The header is included by modules that need to reconstruct constraints after changing dimension order or space structure. It hides the concrete map representation while exposing enough builders for spaces, divs, and reorderings.

## Risks

The API relies on callers to allocate the correct destination length and populate every required destination coefficient. Ownership transfer is nontrivial: the copy functions consume `src` and `dim_map`, and free `dst` on failure.

## Test and Build Signals

Build signals include compilation of all users against the opaque declaration. Runtime signals include correct behavior for all declared builders and no leaks or double frees on both successful and failed constraint-copy operations.
