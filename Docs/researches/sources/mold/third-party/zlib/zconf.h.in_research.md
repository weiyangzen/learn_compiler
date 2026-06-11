# Research: sources/mold/third-party/zlib/zconf.h.in

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/zconf.h.in`
- Purpose: Configuration template that generates `zconf.h`, defining portability macros, symbol prefixing, calling conventions, fundamental typedefs, and large-file behavior.
- Important symbols/configuration: `Z_PREFIX` renaming of nearly all external/internal identifiers, platform normalization (`MSDOS`, `OS2`, `WIN32`), type setup (`Byte`, `uInt`, `uLong`, `z_size_t`, `z_off_t`, `z_off64_t`), DLL export macros (`ZEXTERN`, `ZEXPORT`, `ZEXPORTVA`), and large-file switches (`Z_LFS64`, `Z_LARGE64`, `Z_WANT64`). It also sets compile-time limits like `MAX_MEM_LEVEL` and `MAX_WBITS`.
- Dependencies/integration: Central configuration hub included by `zlib.h`; it conditionally pulls in libc/system headers and shapes the ABI seen by all consumers.
- Risks: Small macro changes here can rename every symbol or change type widths and calling conventions, so generated `zconf.h` must match the compiled library exactly. The large-file aliasing of plain `gzseek/gztell/gzoffset` to `*64` variants is especially ABI-sensitive.
- Study notes: When debugging cross-platform issues, start here: symbol prefixing, exported calling conventions, and file-offset types are all decided in this template.
