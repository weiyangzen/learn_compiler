# Research: sources/mold/third-party/zlib/win32/zlib.def

Source group: `group-007432-63d9e269cc5b`
Grouped report: `Docs/researches/groups/group-007432-63d9e269cc5b_research.md`

## `sources/mold/third-party/zlib/win32/zlib.def`
- Purpose: Windows module-definition file listing DLL exports.
- Important symbols/configuration: Exports public APIs, large-file variants, checksum combiners, and several semi-internal entry points such as `deflateInit_`, `inflateInit2_`, `inflateUndermine`, `inflateValidate`, `inflateCodesUsed`, and `gzgetc_`. It also exports `gzopen_w` for wide-character Windows paths.
- Dependencies/integration: Controls the Windows shared-library ABI surface independently of headers. Consumers linking against the DLL rely on this list.
- Risks: The export list is broader than the strictly documented API, so internal compatibility pressure is higher on Windows. Any mismatch versus implemented symbols or header declarations will show up as link failures or ABI drift.
- Study notes: Compare this with `zlib.h` and `zlib.map` to see which symbols are intentionally public across platforms and which are platform- or linker-script-specific.
