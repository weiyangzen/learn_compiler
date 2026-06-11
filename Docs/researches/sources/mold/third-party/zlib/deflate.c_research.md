# Research: sources/mold/third-party/zlib/deflate.c

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/deflate.c`

Purpose: core DEFLATE encoder implementation for zlib. It owns stream initialization/reset/copy/end, wrapper/header/trailer emission for raw/zlib/gzip modes, window/hash maintenance, and the main compression strategies: stored, fast, slow/lazy, RLE, and Huffman-only.

Important symbols/configuration:
- `block_state` and `compress_func` define the internal strategy interface.
- `configuration_table` maps compression levels to tuning knobs (`good_length`, `max_lazy`, `nice_length`, `max_chain`) and algorithm choice.
- Hash/window macros drive performance-critical paths: `UPDATE_HASH`, `INSERT_STRING`, `CLEAR_HASH`, `FLUSH_BLOCK`, `MAX_DIST`, `MIN_LOOKAHEAD`.
- Public entry points here include `deflateInit_`, `deflateInit2_`, `deflate`, `deflateParams`, `deflateTune`, `deflateBound`, `deflateSetDictionary`, `deflatePrime`, `deflateCopy`, `deflateEnd`.
- `FASTEST`, `GZIP`, `LIT_MEM`, `UNALIGNED_OK`, `ZLIB_DEBUG` materially change code paths and layout assumptions.

Dependencies:
- Includes `deflate.h`, which in turn exposes `deflate_state`, tree APIs, buffer layout macros, and zlib utility types.
- Uses checksum helpers `adler32()` and optionally `crc32()`.
- Relies on tree-building/output helpers `_tr_*()` for block encoding and bit flushing.

Integration role:
- This is the compression engine zlib exports. The examples in this group indirectly depend on its public API behavior (`deflateReset`, `deflateSetDictionary`, `deflatePrime`, flush semantics, trailer handling).
- Wrapper logic is centralized here, so gzip-aware tools like `gzappend` depend on exact bit/trailer behavior.

Risks:
- Heavy macro use and compile-time feature flags create many subtly different builds.
- Buffer aliasing between `pending_buf` and symbol storage is safe only because of the encoded-size analysis in comments; any related change is delicate.
- Bit-level state transitions around `Z_BLOCK`, `Z_FINISH`, `deflatePrime()`, and trailer emission are easy to regress.
- `longest_match()` contains architecture-sensitive optimizations and deliberate reads beyond current lookahead guarded by zeroed high-water bytes.

Study notes:
- Start with `deflateInit2_()`, `lm_init()`, `fill_window()`, and `deflate()` to understand lifecycle.
- Then compare `deflate_fast()`, `deflate_slow()`, `deflate_rle()`, and `deflate_huff()`; they share the same block/tally plumbing but differ in match search policy.
- The comments around `pending_buf` overlay and `deflateBound()` are especially useful for ABI/memory reasoning.
