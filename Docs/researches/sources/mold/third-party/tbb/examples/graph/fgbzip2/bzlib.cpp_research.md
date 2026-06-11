# Research: sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib.cpp

Source group: `group-007395-e48c99c5ec81`
Grouped report: `Docs/researches/groups/group-007395-e48c99c5ec81_research.md`

## `sources/mold/third-party/tbb/examples/graph/fgbzip2/bzlib.cpp`
- Purpose: provide the public bzip2-like API implementation for stream compression/decompression, stdio wrappers, buffer-to-buffer helpers, and version/error utilities.
- Important symbols: allocator hooks (`default_bzalloc`, `default_bzfree`), stream lifecycle (`BZ2_bzCompressInit/End`, `BZ2_bzDecompressInit/End`), compressor state machine (`handle_compress`, `BZ2_bzCompress`), output expansion routines (`unRLE_obuf_to_output_FAST`, `..._SMALL`), stdio wrapper struct `bzFile`.
- Dependencies/integration: owns `EState`/`DState` allocation defined in `bzlib_private.hpp`; delegates block compression to `BZ2_compressBlock` and parsing to `BZ2_decompress`; exports the API declared in `bzlib.hpp`.
- Integration role: this is the codec library layer consumed by `fgbzip2.cpp` through `BZ2_bzBuffToBuffCompress`, and it also exposes standalone file/stream APIs equivalent to libbzip2.
- Risks/study notes: many functions return error codes but some internal helpers abort or `exit`; stream state transitions are strict (`BZ_SEQUENCE_ERROR` on misuse); arithmetic like `items * size` in `default_bzalloc` is unchecked; buffer-to-buffer compression trusts caller-provided output sizing.
