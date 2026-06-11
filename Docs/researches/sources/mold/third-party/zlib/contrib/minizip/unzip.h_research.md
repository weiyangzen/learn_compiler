# Research: sources/mold/third-party/zlib/contrib/minizip/unzip.h

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/unzip.h`
- Purpose: public unzip API for opening archives, iterating entries, reading entry data, and accessing Zip64 metadata.
- Important symbols: opaque `unzFile`, status codes like `UNZ_OK`/`UNZ_BADZIPFILE`/`UNZ_CRCERROR`, metadata structs `unz_global_info64`, `unz_file_info64`, navigation structs `unz_file_pos`/`unz64_file_pos`, and all `unz*` function declarations.
- Dependencies/config: includes `zlib.h`, `ioapi.h`, and optionally `bzlib.h`; defines `Z_BZIP2ED` to expose bzip2-compressed-entry handling.
- Integration role: consumer-facing contract for the unzip side of Minizip, abstracting the callback layer and internal parser state.
- Risks: API is stateful and sequential; many 32-bit compatibility variants truncate 64-bit data; callers must pair `unzOpenCurrentFile*` and `unzCloseCurrentFile` correctly to avoid leaks or invalid state.
- Study notes: this header cleanly separates archive browsing from entry streaming, and exposes both classic and Zip64 forms for most metadata/navigation operations.
