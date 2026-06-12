# Research: sources/llvm-project/polly/lib/External/isl/isl_vertices.c

## Purpose
Implements isl vertex enumeration and cell/edge bookkeeping for bounded basic sets, turning constraint systems into vertices, rays, and vertex maps used by higher-level geometry queries.

## Important APIs/Data Structures
- Visible entry points/functions/classes: `add_vertex`, `is_independent`, `can_select`, `free_chamber_list`, `bset_covers_tab`, `can_intersect`, `add_chamber`, `free_todo`, `init_todo`, `has_opposite`, `update_todo`, `isl_vertex_get_id`, `isl_vertices_foreach_disjoint_cell`, `isl_vertices_foreach_cell`, `isl_vertices_foreach_vertex`, `isl_cell_foreach_vertex`, `isl_vertices_get_n_vertices`, `call_on_simplex`, and 2 more
- Visible data structures/types: `isl_cell`, `isl_chamber`, `isl_chamber_list`, `isl_facet_todo`, `isl_tab`, `isl_tab_undo`, `isl_vertex`, `isl_vertex_list`, `isl_ineq_type`
- Preprocessor/configuration symbols: `SELECTED`, `DESELECTED`, `UNSELECTED`

## Control Flow
- Runtime behavior is organized around 21 visible function definitions. Local flow uses 36 `for` loops, 3 `while` loops, and 175 `if` tokens, indicating the main paths are validation/error checks around iterative constraint, schedule, printing, or pass-management operations.

## Dependencies
- Direct includes: `isl_map_private.h`, `isl_aff_private.h`, `isl/set.h`, `isl_seq.h`, `isl_tab.h`, `isl_space_private.h`, `isl_morph.h`, `isl_vertices_private.h`, `isl_mat_private.h`, `isl_vec_private.h`
- Frequent local/external calls visible in this file: `free`, `isl_basic_set_copy`, `isl_basic_set_free`, `isl_vertices_free`, `isl_alloc_array`, `isl_vec_free`, `isl_tab_rollback`, `isl_tab_free`, `isl_calloc_type`, `isl_tab_snap`, `isl_vertices_copy`, `isl_basic_set_dim`

## Integration Points
- Integrated into Polly through the vendored isl library. Public-facing behavior reaches Polly through isl APIs, while many files here are private implementation or generator templates.

## Risks
- Arithmetic is over exact integer/rational polyhedral state; sign, normalization, and emptiness mistakes can silently produce wrong geometry.

## Test/Build Signals
- Build signal is successful compilation of vendored isl within Polly; behavioral signal comes from isl/Polly tests that exercise the affected geometry, printing, schedule, or conversion path.

## Local Notes
- Source footprint: 1626 lines in `isl_vertices.c`.
- Local comment signal: * Copyright 2010 INRIA Saclay * * Use of this software is governed by the MIT license * * Written by Sven Verdoolaege, INRIA Saclay - Ile-de-France, * Parc Club
- Local comment signal: Prepend a vertex to the linked list "list" based on the equalities in "tab". * Return isl_bool_true if the vertex was actually added and * isl_bool_false otherw
- Local comment signal: Compute the parametric vertices and the chamber decomposition * of an empty parametric polytope.
