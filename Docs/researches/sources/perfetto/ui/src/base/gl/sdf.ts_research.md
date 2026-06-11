# Research: sources/perfetto/ui/src/base/gl/sdf.ts

Source group: `group-007573-fa8be93f2187`
Grouped report: `Docs/researches/groups/group-007573-fa8be93f2187_research.md`

## `sources/perfetto/ui/src/base/gl/sdf.ts`
- Purpose: CPU generation of polygon signed distance fields plus texture upload helper.
- Important symbols: `generatePolygonSDF`, `createSDFTexture`, private `sdSegment`, `isInsidePolygon`, `sdPolygon`.
- Dependencies: `Point2D`, WebGL2.
- Integration role: enables resolution-independent rendering of marker shapes such as chevrons.
- Risks: O(texture_size^2 * vertex_count) generation cost is acceptable for small static textures but not dynamic large shapes. `createSDFTexture` uses non-null assertion on `gl.createTexture()`.
- Study notes: alpha channel stores the normalized SDF with `0.5` representing the boundary.
