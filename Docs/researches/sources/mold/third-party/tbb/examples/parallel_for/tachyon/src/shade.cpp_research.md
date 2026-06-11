# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/shade.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/shade.cpp`
Surface shading core. `shader()` finds the closest hit, evaluates the object’s texture function, accumulates diffuse and optional Phong lighting with per-light shadow rays, then spawns recursive reflection and transmission rays via `shade_reflection()` and `shade_transmission()`; `shade_phong()` computes a half-vector term. Depends on global `lightlist`, intersection machinery, tracing, and many vector/color helpers from unseen headers. Risks: it reuses a shared intersection buffer recursively, shadow rays mutate `incident->serial`, and no Fresnel/refraction model is present.
