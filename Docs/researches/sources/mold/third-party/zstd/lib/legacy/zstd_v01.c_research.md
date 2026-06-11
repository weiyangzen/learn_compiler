# Research: sources/mold/third-party/zstd/lib/legacy/zstd_v01.c

Source group: `group-007442-7cd19ca35b60`
Grouped report: `Docs/researches/groups/group-007442-7cd19ca35b60_research.md`

## `sources/mold/third-party/zstd/lib/legacy/zstd_v01.c`
- Purpose: self-contained legacy Zstd v0.1.x decompressor. It embeds old FSE and Huff0 decode logic plus frame/block/streaming decode entry points so newer code can still read very early Zstd frames.
- Important symbols/configuration: `ZSTD_magicNumber` is `0xFD2FB51E` and is read with `ZSTD_readBE32()`, so this format expects a big-endian frame magic. Core block constants include `BLOCKSIZE`, `MINMATCH`, `LLbits`/`MLbits`/`Offbits`, and FSE/HUF table-log caps such as `LLFSELog`, `MLFSELog`, `OffFSELog`, `HUF_MAX_TABLELOG`. Public entry points are `ZSTDv01_decompress()`, `ZSTDv01_decompressDCtx()`, `ZSTDv01_findFrameSizeInfoLegacy()`, and the streaming trio `ZSTDv01_resetDCtx()` / `ZSTDv01_nextSrcSizeToDecompress()` / `ZSTDv01_decompressContinue()`.
- Dependencies: includes `zstd_v01.h`, `../common/compiler.h`, and `../common/error_private.h`, then redefines a large amount of low-level support locally: endian reads, bitstream handling, FSE table builders/decoders, and Huffman table readers/decoders.
- Integration role: this file is effectively a compatibility island. Higher-level legacy dispatch can call its exported `ZSTDv01_*` API without depending on modern zstd internals, while the file itself owns all format-specific decode behavior for v0.1 frames.
- Risks: `bt_rle` blocks are explicitly unsupported in frame decode paths and return `ERROR(GENERIC)`; there is dense pointer arithmetic with many “should never happen” assumptions; `ZSTD_execSequence()` and related code guard many overrun cases but still relies on delicate overlap logic and wild-copy behavior; the file duplicates old entropy implementations, so bug fixes in newer shared code will not automatically propagate here.
- Study notes: the decode pipeline is `frame header -> block header -> literals block -> sequence headers/FSE tables -> sequence replay -> trailing literals`. The v0.1 literal path is unusual because compressed literals are decoded to the end of the destination buffer (`oend - litSize`) and then consumed backward via pointers.
