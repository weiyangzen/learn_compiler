# Research: sources/pkg-config/glib/glib/gconvert.h

Source group: `group-007612-8c76a73ba55d`
Grouped report: `Docs/researches/groups/group-007612-8c76a73ba55d_research.md`

## `sources/pkg-config/glib/glib/gconvert.h`
- Purpose: public declarations for charset conversion, locale conversion, filename conversion, and URI/file-name helpers.
- Important symbols: `GConvertError` enum and `G_CONVERT_ERROR` quark; opaque `GIConv`; the `g_convert*`, `g_locale_*`, `g_filename_*`, and URI list APIs.
- Configuration/ABI: functions are annotated with `GLIB_AVAILABLE_IN_*` and `G_GNUC_MALLOC`; on Windows, macro remapping exposes UTF-8-specific symbol names (`g_filename_to_utf8_utf8`, etc.) while preserving source compatibility.
- Dependencies: `glib/gerror.h` plus standard GLib visibility/import machinery.
- Integration role: establishes the public contract consumed by higher-level GLib and GTK code for encoding boundaries.
- Risks: callers need to respect ownership and byte-count out-parameters; Windows macro aliasing means symbol-level ABI and source-level names intentionally diverge.
- Study notes: the header reflects GLib’s design choice that UTF-8 is the library’s internal string encoding, with explicit adapters at OS and file-system boundaries.
