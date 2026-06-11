# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/triangle.cpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/triangle.cpp`
- Purpose: Implements triangle object creation, intersection, normals, and bounding boxes.
- Key symbols: `newtri`, `newstri`, `tri_intersect`, `tri_normal`, `stri_normal`, `tri_bbox`, plus `tri_methods`/`stri_methods`.
- Dependencies/integration: Uses `object_methods`, custom allocators, vector math, `add_intersection`, and the `TRIANGLE_PRIVATE` structs from the header.
- Risks/study notes: Intersection is Möller-Trumbore style and adds all hits without checking `t > 0` locally, so downstream filtering matters; smoothed normals do not flip against incident direction, unlike flat normals.
