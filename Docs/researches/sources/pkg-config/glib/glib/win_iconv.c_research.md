# Research: sources/pkg-config/glib/glib/win_iconv.c

Source group: `group-007630-6c62d17a2ba3`
Grouped report: `Docs/researches/groups/group-007630-6c62d17a2ba3_research.md`

## `sources/pkg-config/glib/glib/win_iconv.c`
- Purpose: Windows `iconv` implementation that first tries a dynamically loaded libiconv-compatible DLL and otherwise falls back to an internal converter built on Win32 APIs (`MultiByteToWideChar`, `WideCharToMultiByte`, optionally `mlang.dll`).
- Important symbols: exported `iconv_open()`, `iconv_close()`, `iconv()`; internal state structs `csconv_t` and `rec_iconv_t`; per-encoding handlers like `kernel_mbtowc`, `mlang_wctomb`, `utf16_*`, `utf32_*`, `iso2022jp_*`; huge `codepage_alias[]` lookup table; compatibility remap tables for CP932/EUC-JP/ISO-2022-JP.
- Configuration paths: `DEFAULT_LIBICONV_DLL`, optional `USE_LIBICONV_DLL`, `MAKE_DLL`, `MAKE_EXE`; runtime env `WINICONV_LIBICONV_DLL` accepts a comma-separated DLL list; `GLIB_COMPILATION` changes default UTF-16/32 endianness aliases.
- Dependencies: Win32 headers/APIs, CRT `_errno`, optional `mlang.dll`, optional imported libiconv DLL exposing either `iconv_*` or `libiconv_*`.
- Integration role: acts as compatibility glue for GLib/pkg-config builds on Windows where native iconv is absent or inconsistent; includes a standalone test CLI under `MAKE_EXE`.
- Risks/study notes: comments explicitly warn conversion is not strict enough for validation; several codepages have hand-written length/state logic; BOM handling mutates source codepage state mid-stream; libiconv DLL probing relies on PE import table walking and 32-bit-style casts (`DWORD`/module-base arithmetic), which is portability-sensitive.
