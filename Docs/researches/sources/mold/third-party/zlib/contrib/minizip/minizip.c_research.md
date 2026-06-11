# Research: sources/mold/third-party/zlib/contrib/minizip/minizip.c

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/minizip.c`
- Purpose: command-line zip creation/appending demo built on `zip.h`.
- Important symbols: `filetime`, `check_exist_file`, `getFileCrc`, `isLargeFile`, option parsing for `-o/-a/-0..-9/-p/-j`, and the core `zipOpenNewFileInZip3_64` write loop.
- Dependencies/config: uses `zip.h`, zlib `crc32_z`, large-file stdio macros, and optional Win32 callback setup through `fill_win32_filefunc64A`.
- Integration role: sample producer for Minizip archives, including Zip64 detection and optional legacy password encryption.
- Risks: password mode depends on weak traditional ZIP crypto; prompts are interactive and block automation unless flags are passed; Zip64 decision is based on source file size only; path stripping only removes leading separators or optionally keeps basename.
- Study notes: demonstrates required pre-CRC step for encrypted files and the raw file streaming model expected by the zip API.
