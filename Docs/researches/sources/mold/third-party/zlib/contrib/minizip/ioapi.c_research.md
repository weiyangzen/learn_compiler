# Research: sources/mold/third-party/zlib/contrib/minizip/ioapi.c

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/ioapi.c`
- Purpose: default file-I/O adapter layer for Minizip, including 32-bit/64-bit bridging helpers and stdio-backed callback tables.
- Important symbols: `call_zopen64`, `call_zseek64`, `call_ztell64`, `fill_zlib_filefunc64_32_def_from_filefunc32`, `fill_fopen_filefunc`, `fill_fopen64_filefunc`.
- Dependencies/config: platform-dependent `FOPEN_FUNC`/`FTELLO_FUNC`/`FSEEKO_FUNC` macros select normal or 64-bit stdio entry points; uses callback types from `ioapi.h`.
- Integration role: decouples unzip/zip core logic from the underlying filesystem API, enabling alternate backends and Zip64-aware offsets.
- Risks: 64-to-32 fallback truncation returns `-1` when offset cannot fit; open modes are minimal (`rb`, `r+b`, `wb`); callback layer does not add extra validation beyond stdio return codes.
- Study notes: the 64/32 bridge structure is central to Minizip portability: core code consumes one abstract interface even when callers only provide legacy 32-bit callbacks.
