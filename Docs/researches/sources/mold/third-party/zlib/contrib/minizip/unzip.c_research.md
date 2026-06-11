# Research: sources/mold/third-party/zlib/contrib/minizip/unzip.c

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/unzip.c`
- Purpose: core Minizip unzip implementation, including central-directory parsing, file iteration, Zip64 handling, decompression, optional bzip2 support, and legacy decryption.
- Important symbols: internal states `unz64_s` and `file_in_zip64_read_info_s`; directory search helpers `unz64local_SearchCentralDir`/`SearchCentralDir64`; metadata readers `unz64local_getShort/getLong/getLong64`; public API surface such as `unzOpen*`, `unzGetCurrentFileInfo*`, `unzGoTo*`, `unzOpenCurrentFile3`, `unzReadCurrentFile`, `unzCloseCurrentFile`.
- Dependencies/config: relies on `ioapi.h` callback ABI, zlib inflate, optional `bzlib.h` when `HAVE_BZIP2`, and `crypt.h` unless `NOUNCRYPT` disables decryption logic.
- Integration role: this is the main library implementation behind `unzip.h`; all archive traversal and entry extraction flow through this file.
- Risks: heavy manual parsing and state management; many legacy compatibility hacks around 32-bit vs 64-bit sizes; decryption is traditional ZIP only; `unzReadCurrentFile` mixes compressed/raw/decompressed paths and is easy to break if modified carelessly.
- Study notes: the core model is “current file” stateful iteration over central-directory entries, followed by a separate per-entry read state that tracks compression, CRC, offsets, and local extra-field access.
