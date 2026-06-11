# Research: sources/mold/third-party/zstd/lib/compress/fse_compress.c

Source group: `group-007436-9b9891c7eb32`
Grouped report: `Docs/researches/groups/group-007436-9b9891c7eb32_research.md`

## `sources/mold/third-party/zstd/lib/compress/fse_compress.c`
Purpose: Finite State Entropy encoder-side implementation, covering CTable construction, normalized count serialization, count normalization, and bitstream encoding using a prebuilt table.

Important symbols/configuration:
- Template-oriented compile contract:
  - requires `FSE_FUNCTION_EXTENSION` and `FSE_FUNCTION_TYPE`
  - uses `FSE_FUNCTION_NAME`/`FSE_TYPE_NAME` concatenation macros
- Core builders:
  - `FSE_buildCTable_wksp()`
  - `FSE_buildCTable_rle()`
- Header/stat encoding:
  - `FSE_NCountWriteBound()`
  - `FSE_writeNCount_generic()`
  - `FSE_writeNCount()`
- Table-log selection/normalization:
  - `FSE_minTableLog()`
  - `FSE_optimalTableLog_internal()`, `FSE_optimalTableLog()`
  - `FSE_normalizeM2()`
  - `FSE_normalizeCount()`
- Data encoding:
  - `FSE_compress_usingCTable_generic()`
  - `FSE_compress_usingCTable()`
  - `FSE_compressBound()`
- Dependency toggles request malloc and 64-bit math from `zstd_deps.h`.

Dependencies:
- Histogram source counts via `hist.h`.
- Bitstream writer via `bitstream.h`.
- Core FSE types/constants via `fse.h`.
- Error handling via `error_private.h`.
- `bits.h` for `ZSTD_highbit32`.
- `mem.h` helpers like `MEM_write64`.

Integration role:
- This is the encoder half of zstd’s entropy backend for FSE-coded metadata/streams.
- Used directly for FSE blocks and indirectly by Huffman weight compression in `huf_compress.c`.
- Workspace APIs reduce stack pressure and permit external memory management.

Risks:
- Many routines rely on strict table/workspace sizing and alignment; failures return encoded error values, not C exceptions.
- `FSE_buildCTable_wksp()` contains performance-specialized symbol spreading, including controlled writes past nominal table end into scratch padding; callers must satisfy layout assumptions.
- `FSE_normalizeCount()` has corner-case fallback logic (`FSE_normalizeM2`) that is easy to break if altered.
- Compression can legitimately return `0` to mean “not compressible / not enough room”, which callers must distinguish from error-coded `size_t`.

Study notes:
- Learn the pipeline in order: histogram -> normalize -> write NCount -> build CTable -> encode symbols.
- The table-spread logic is central to FSE; the comments link it to the underlying distribution method.
- Watch the distinction between true errors (`ERROR(...)`) and “no compression benefit” returns.
