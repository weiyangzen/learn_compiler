# Research: sources/pkg-config/glib/glib/gfileutils.h

Source group: `group-007614-62afa9032eff`
Grouped report: `Docs/researches/groups/group-007614-62afa9032eff_research.md`

## `sources/pkg-config/glib/glib/gfileutils.h`
Declares GLib file/path utility API and platform path-separator macros. Key symbols: `GFileError`, `GFileTest`, `g_file_get_contents()`, `g_file_set_contents()`, temp-file helpers (`g_mkdtemp[_full]`, `g_mkstemp[_full]`, `g_file_open_tmp()`, `g_dir_make_tmp()`), path builders, `g_mkdir_with_parents()`, basename/dirname helpers, and Win32 UTF-8 remapping macros (`g_file_test` etc. redirect to `_utf8` variants under `G_OS_WIN32`). Dependencies are `gerror.h` and GLib availability/deprecation macros; integration role is public ABI surface for filesystem and pathname behavior across Unix/Windows. Risks/study notes: callers must free returned strings, platform behavior is intentionally divergent via separator macros and Win32 macro substitution, and deprecated `g_basename`/`g_dirname` compatibility remains part of the exposed API.
