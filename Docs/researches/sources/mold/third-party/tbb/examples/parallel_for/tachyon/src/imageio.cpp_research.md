# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imageio.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imageio.cpp`
Dispatch layer for image loading. `readimage()` chooses a loader based on filename substring, only actually supports PPM and TGA in this subset, maps some failures to warnings, and synthesizes a 2x2 white image via `fakeimage()` when loading fails. Depends on `readppm`, `readtga`, `rt_getmem`, and `rawimage`. Risk: extension detection is substring-based and case-sensitive, unsupported formats silently degrade to white textures, and JPEG support exists elsewhere but is not wired in here.
