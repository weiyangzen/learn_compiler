# Research: sources/mold/third-party/zstd/programs/fileio.c

Source group: `group-007448-65a0c6593dba`
Grouped report: `Docs/researches/groups/group-007448-65a0c6593dba_research.md`

## `sources/mold/third-party/zstd/programs/fileio.c`
- Purpose: main CLI file processing engine for compression, decompression, passthrough, frame listing, destination-name derivation, signal handling, dictionary loading, and multi-file orchestration across zstd/gzip/xz-lzma/lz4 formats.
- Important symbols/configuration: `FIO_createPreferences()` and `FIO_createContext()` initialize runtime knobs and file-batch state; `FIO_createCResources()` / `FIO_createDResources()` build zstd contexts, dictionaries, and async IO pools; `FIO_compressZstdFrame()` contains the core streaming compression loop plus adaptive compression-level tuning; `FIO_decompressFrames()` dispatches by magic number to zstd/gz/lzma/lz4 decoders or pass-through; `FIO_listMultipleFiles()` parses frame headers manually for `--list`.
- Dependencies: central integration point for `fileio_asyncio.h`, `fileio_common.h`, `fileio_types.h`, `util.h`, `timefn.h`, zstd static APIs, optional zlib/lzma/lz4 backends, and platform-specific file APIs/mmap.
- Integration role: this is effectively the CLI runtime for file-based operations. It translates user preferences into backend parameters, manages file lifecycle and metadata propagation, selects codecs, and uses async read/write pools to overlap IO with codec work.
- Risks: many paths `exit()` on error via `EXM_THROW`; static destination-name buffers in `FIO_determineCompressedName()` / `FIO_determineDstName()` are not thread-safe; signal handlers manipulate global state (`g_artefact`); patch-from mode mutates memory limits and compression params dynamically; multiple-file concat mode intentionally loses filename/dir metadata; format support is heavily compile-time-gated by feature macros.
- Study notes: for compression, follow `FIO_compressFilename()` -> `FIO_createCResources()` -> `FIO_compressFilename_srcFile()` -> `FIO_compressZstdFrame()`; for decompression, follow `FIO_decompressFilename()` -> `FIO_decompressFrames()`. The file also doubles as a format multiplexer and metadata-preserving file copier, not just a zstd wrapper.
