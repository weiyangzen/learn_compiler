# Research: sources/llvm-project/polly/lib/External/isl/isl_vertices_private.h

## Purpose
Declares private vertex and cell data structures shared by the vertex implementation and internal isl users that need access beyond the public API.

## Important APIs/Data Structures
- Visible data structures/types: `isl_cell`, `isl_chamber`, `isl_external_vertex`, `isl_morph`, `isl_vertex`, `isl_vertices`
- Preprocessor/configuration symbols: `ISL_VERTICES_PRIVATE_H`

## Control Flow
- There is little runtime control flow in this file; it supplies declarations, macros, or configure-time substitutions consumed elsewhere.

## Dependencies
- Direct includes: `isl/set.h`, `isl/vertices.h`
- Frequent local/external calls visible in this file: `isl_stat`

## Integration Points
- Integrated into Polly through the vendored isl library. Public-facing behavior reaches Polly through isl APIs, while many files here are private implementation or generator templates.

## Risks
- Arithmetic is over exact integer/rational polyhedral state; sign, normalization, and emptiness mistakes can silently produce wrong geometry.

## Test/Build Signals
- Build signal is successful compilation of vendored isl within Polly; behavioral signal comes from isl/Polly tests that exercise the affected geometry, printing, schedule, or conversion path.

## Local Notes
- Source footprint: 71 lines in `isl_vertices_private.h`.
- Local comment signal: ifndef ISL_VERTICES_PRIVATE_H
- Local comment signal: if defined(__cplusplus)
- Local comment signal: A parametric vertex. "vertex" contains the actual description * of the vertex as a singleton parametric set. "dom" is the projection * of "vertex" onto the para
