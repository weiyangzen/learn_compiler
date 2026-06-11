# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/camera.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/camera.cpp`
Computes primary rays from scene camera parameters. `camray()` derives image-plane size from resolution, aspect ratio, and zoom; offsets along `camrightvec` and `camupvec`; then returns a ray from `camcent` toward the pixel center with `RT_RAY_REGULAR`. Depends on `scenedef` camera fields and vector helpers. Risk: direction is intentionally left unnormalized and half-pixel sampling is simplistic, so antialiasing/jitter must happen elsewhere.
