# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/intersect.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/intersect.cpp`
Core object-list and hit-list management. `new_objectid()` and `add_object()` manage global IDs and the root list; `intersect_objects()` dispatches through every root object; `reset_intersection()`, `add_intersection()`, `closest_intersection()`, and `shadow_intersection()` manage per-ray hit data and early shadow termination. Depends on `global.cpp` state and `object_methods`. Risks: hit list capacity is defined elsewhere and unchecked here, `free_objects()` assumes a non-null list and frees the final node directly, and `add_intersection()` is append-only rather than sorted.
