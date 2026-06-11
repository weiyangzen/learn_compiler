# Research: sources/mold/third-party/zlib/deflate.h

Source group: `group-007430-c7f5c3d537bb`
Grouped report: `Docs/researches/groups/group-007430-c7f5c3d537bb_research.md`

## `sources/mold/third-party/zlib/deflate.h`

Purpose: private header defining the in-memory encoder state and internal constants/macros for `deflate.c` and tree code. Not intended for external consumers.

Important symbols/configuration:
- Compression-format constants: `LENGTH_CODES`, `LITERALS`, `D_CODES`, `BL_CODES`, `MAX_BITS`, `Buf_size`.
- Stream status constants: `INIT_STATE`, `GZIP_STATE`, `EXTRA_STATE`, `NAME_STATE`, `COMMENT_STATE`, `HCRC_STATE`, `BUSY_STATE`, `FINISH_STATE`.
- Core type definitions: `ct_data`, `tree_desc`, `Pos`, `Posf`, `IPos`, `deflate_state`.
- `deflate_state` holds wrapper state, sliding window/hash chains, match heuristics, Huffman trees, symbol buffers, bit buffer, and high-water mark.
- Build knobs: `GZIP` is enabled unless `NO_GZIP`; `LIT_MEM` changes literal/distance buffering layout and `LIT_BUFS`.
- Hot macros: `put_byte`, `MIN_LOOKAHEAD`, `MAX_DIST`, `WIN_INIT`, `d_code`, `_tr_tally_lit`, `_tr_tally_dist`.

Dependencies:
- Includes `zutil.h` for zlib base types/macros and likely `MAX_MATCH`, `MIN_MATCH`, allocators, utility routines.
- Declares tree-layer functions implemented elsewhere (`trees.c`).

Integration role:
- Defines the ABI between `deflate.c` and tree/bitstream code.
- Layout details here matter to `deflateCopy()` and to compile-time options such as `LIT_MEM`.

Risks:
- `deflate_state` layout is tightly coupled to macro-expanded code in `deflate.c`.
- The tally macros directly mutate tree frequencies and symbol buffers; misuse would corrupt block accounting.
- The header documents several 16-bit/64K-era constraints that still shape table sizes and index types.

Study notes:
- Read this alongside `deflate.c`; many fields are only meaningful in the context of lifecycle code there.
- The best anchors are `window`/`prev`/`head`, `sym_buf` or `d_buf`/`l_buf`, and the `bi_buf`/`bi_valid` bit writer state.
