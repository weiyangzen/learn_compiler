# Research: sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ppm.cpp

Source group: `group-007397-f86be085532b`
Grouped report: `Docs/researches/groups/group-007397-f86be085532b_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for/tachyon/src/ppm.cpp`
PPM reader for binary `P6` files. `getint()` skips `#` comments token-by-token; `readppm()` validates magic, reads width/height/maxval, allocates `3*x*y` bytes, and reads raw pixel data. Depends on `rt_getmem` and image error codes. Risks: opens in text mode `"r"` rather than binary, comment handling is basic, and no maxval scaling is done.
