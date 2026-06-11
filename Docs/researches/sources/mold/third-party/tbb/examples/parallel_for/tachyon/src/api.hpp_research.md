# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/api.hpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/api.hpp`
Public driver-facing raytracer API. Defines `apiflt` precision switch via `USESINGLEFLT`, opaque `SceneHandle`, `apitexture`, texture mode constants, scene/camera/object creation entry points, and Phong constants. Depends on `color`/`vector` types from unseen headers and is the integration seam used by `parse.cpp`, `main.cpp`, and geometry builders. Risk: this header exposes many raw `void *` handles and magic integer modes, so ABI misuse is easy; study it first as the canonical object/scene contract.
