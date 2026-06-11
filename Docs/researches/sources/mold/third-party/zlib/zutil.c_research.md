# Research: sources/mold/third-party/zlib/zutil.c

Source group: `group-007433-1a411edca47d`
Grouped report: `Docs/researches/groups/group-007433-1a411edca47d_research.md`

## `sources/mold/third-party/zlib/zutil.c`
- **Purpose / symbols:** Core zlib utility implementation: `z_errmsg`, `zlibVersion()`, `zlibCompileFlags()`, `zError()`, optional debug hooks, fallback `zmem*()` helpers, and default/special-case allocators `zcalloc()` / `zcfree()`. `zlibCompileFlags()` encodes ABI-relevant compile-time traits like integer widths, `z_off_t` size, WinAPI, CRC table mode, gzip support, and snprintf/vsnprintf behavior.
- **Dependencies / role / risks / notes:** Depends on internal headers `zutil.h` and optionally `gzguts.h`; integrates with all compression/decompression code via error strings, memory helpers, and allocator macros. Risk is mainly legacy portability code: 16-bit DOS/Turbo C branches use pointer normalization tables and are explicitly not concurrency-safe; fallback `malloc(items * size)` lacks overflow checks by modern standards. Study `ERR_MSG`, `Z_SOLO`, `HAVE_MEMCPY`, and `MY_ZCALLOC` paths together with `zutil.h`.
