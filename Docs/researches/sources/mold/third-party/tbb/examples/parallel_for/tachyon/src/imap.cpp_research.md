# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imap.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/imap.cpp`
Image-map cache and bilinear sampling implementation. `ResetImages()` clears the global table, `AllocateImage()` interns filenames, `LoadImage()` lazily calls `readimage()`, `ImageMap()` performs bilinear interpolation in `[0,1]` UV space, and `DeallocateImage()` frees pixel data. Depends on `imageio.hpp`, `util.hpp`, and global `imagelist/numimages`. Risks: no bounds check on `numimages < MAXIMGS`, bilinear sampling can read `x2/y2` past the last pixel at `u==1` or `v==1`, and the header typo `ResetImage` vs `ResetImages` can mislead users.
