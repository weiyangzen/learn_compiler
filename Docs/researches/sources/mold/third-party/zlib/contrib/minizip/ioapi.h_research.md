# Research: sources/mold/third-party/zlib/contrib/minizip/ioapi.h

Source group: `group-007428-2663f4fbcdaa`
Grouped report: `Docs/researches/groups/group-007428-2663f4fbcdaa_research.md`

## `sources/mold/third-party/zlib/contrib/minizip/ioapi.h`
- Purpose: public callback ABI for Minizip file access, with Zip64 type definitions and helper macros.
- Important symbols: `ZPOS64_T`, `zlib_filefunc_def`, `zlib_filefunc64_def`, `zlib_filefunc64_32_def`, and dispatch macros `ZOPEN64`, `ZTELL64`, `ZSEEK64`, `ZREAD64`, `ZWRITE64`.
- Dependencies/config: sets large-file feature macros on non-Windows/non-Apple builds; conditionally maps `fopen64`/`ftello64`/`fseeko64` for BSD/MSVC and custom configurations.
- Integration role: this is the abstraction boundary consumed by `zip.c`/`unzip.c`; custom storage layers plug in here.
- Risks: type and macro selection is heavily preprocessor-driven, so build environments can subtly affect ABI and large-file behavior; `ZPOS64_T` width depends on config/header availability.
- Study notes: understanding this header is prerequisite to following Minizip’s Zip64 support and Windows-specific I/O replacement paths.
