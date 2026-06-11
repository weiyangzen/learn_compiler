# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/jpeg.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/jpeg.cpp`
Optional JPEG decoder shim. Without `USEJPEG`, `readjpeg()` returns `IMAGEUNSUP`; with it, the file uses libjpeg decompression into an RGB buffer. Depends on `imageio.hpp` codes and optionally `jpeglib.hpp`. Risks: the enabled path uses `malloc` instead of tracked allocator and explicitly accepts libjpeg’s fatal `exit()`-based error handling.
