# Research: sources/llvm-project/polly/lib/External/isl/include/isl/vertices.h

## Purpose

`vertices.h` declares APIs for computing and traversing vertices and cells of a basic set. It exposes opaque vertex/cell/vertices handles, accessors for vertex domains and expressions, and callback-based traversal over vertices and cells.

## Important APIs and Data Structures

- Opaque handles are `isl_vertex`, `isl_cell`, and `isl_vertices`.
- Vertex APIs include `isl_vertex_get_ctx`, `isl_vertex_get_id`, `isl_vertex_get_domain`, `isl_vertex_get_expr`, and `isl_vertex_free`.
- Collection APIs include `isl_basic_set_compute_vertices`, `isl_vertices_get_ctx`, `isl_vertices_get_n_vertices`, `isl_vertices_foreach_vertex`, `isl_vertices_foreach_cell`, and `isl_vertices_free`.
- Cell APIs include `isl_cell_get_ctx`, `isl_cell_get_domain`, `isl_cell_foreach_vertex`, and `isl_cell_free`.

## Control Flow

Callers compute a vertex collection from an `isl_basic_set`, inspect the number of vertices, iterate vertices and cells using callbacks, extract per-vertex affine expressions/domains or per-cell domains, then free the handles. Callback functions receive taken vertex/cell-related objects where annotated and must return `isl_stat` to continue or signal failure.

## Dependencies

The header includes `isl/aff_type.h` and `isl/set_type.h`, relying on opaque affine and basic-set declarations. It uses isl context, size/status types, ownership annotations, and C++ linkage guards.

## Integration Points

Vertex enumeration connects polyhedral set representation to geometric decomposition. It can support code generation, visualization, optimization heuristics, and tests that need the vertices of a parameterized polyhedron. The returned `isl_multi_aff` expressions tie the geometry back into isl affine APIs.

## Risks

Vertex computation can be expensive for high-dimensional or complex basic sets. IDs and counts use `isl_size`, so error states need checking. Callback ownership mistakes can leak vertex/cell handles. The API is specific to `isl_basic_set`; callers with general sets or union sets must decompose them first.

## Test and Build Signals

Build signals include successful inclusion with affine and set type headers. Runtime signals include expected vertex counts for simple polytopes, correct affine expressions and domains, callback traversal over all vertices/cells, correct error propagation from callbacks, and memory-clean execution after freeing collections.
