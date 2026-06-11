# Research: sources/mold/third-party/zlib/os400/zlib.inc

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/os400/zlib.inc`
- Purpose: OS/400 ILE RPG400 binding layer for zlib, exposing constants, `z_stream` layout, scalar typedefs, and RPG procedure prototypes for most public APIs.
- Important symbols/configuration: `ZLIB_VERSION`, flush/error/strategy constants, `z_stream` DS, `gzFile`, `z_off_t`/`z_off64_t`, and `LARGE_FILES` conditionals that switch `gzopen/gzseek/gztell/gzoffset` to 64-bit entry points. The header also documents a non-C calling convention quirk: RPG callers must pass `ZLIB_VERSION` and `%size(z_stream)` explicitly to init wrappers because macros are unavailable.
- Dependencies/integration: Directly binds to exported C procedures via `extproc(...)`; this is an ABI-facing adapter rather than an implementation file.
- Risks: The version constants appear stale versus the C headers in this subset (`ZLIB_VERNUM` here is `X'12a0'`, while `zlib.h` says `0x1310`), which is a compatibility hazard for callers relying on version checks. The `z_stream` field layout must exactly match the C ABI; any drift would silently corrupt calls.
- Study notes: Compare this file against `zlib.h` when auditing platform bindings, especially init macro expansion, 64-bit offset selection, and the `z_stream` memory layout.
