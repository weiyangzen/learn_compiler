# Research: sources/mold/third-party/zlib/contrib/minizip/zip.c

Source group: `group-007429-21cbe83dc556`
Grouped report: `Docs/researches/groups/group-007429-21cbe83dc556_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/zip.c`
- Purpose: MiniZip writer implementation for creating/appending ZIP archives, including Zip64 support, optional BZIP2 compression, and legacy PKZIP-style encryption.
- Important symbols: `zip64_internal` owns archive state, `curfile64_info` owns per-entry state, `Write_LocalFileHeader()`, `zipOpenNewFileInZip4_64()`, `zipWriteInFileInZip()`, `zipCloseFileInZipRaw64()`, and `zipClose()` drive the write lifecycle; `LoadCentralDirectoryRecord()` supports append-to-existing ZIP.
- Dependencies/config: relies on `zlib.h`, `zip.h`, `ioapi`-style file callbacks via `zlib_filefunc64_32_def`; feature gates are `NO_ADDFILEINEXISTINGZIP`, `NOCRYPT`, and `HAVE_BZIP2`.
- Integration role: this is the concrete implementation behind the public `zip*` API exported from `zip.h`, and it also contributes ABI-visible Zip64 append behavior and extra-field handling.
- Risks: manual buffer/header construction is error-prone; `zipRemoveExtraInfoBlock()` uses unaligned `short*` reads and trusts extra-field structure; fixed `size_centralExtraFree = 32` limits later Zip64 metadata growth; append logic rejects multi-disk ZIPs and assumes standard EOCD layouts.
- Study notes: trace entry creation through local header -> streaming compression/encryption -> central directory accumulation -> EOCD/Zip64 EOCD emission; the local header is patched after data is written, so Zip64 opt-in at open time is mandatory for oversized entries.
