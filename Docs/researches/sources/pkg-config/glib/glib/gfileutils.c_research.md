# Research: sources/pkg-config/glib/glib/gfileutils.c

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gfileutils.c`
- Purpose: large portability layer for file/path/tempfile utilities, filename-encoding-aware file IO, path manipulation, and `G_FILE_ERROR` mapping.
- Important symbols/config: implements `g_mkdir_with_parents`, `g_file_test`, `g_file_error_from_errno`, `g_file_get_contents`, `g_file_set_contents`, temporary-file helpers (`g_mkstemp[_full]`, `g_mkdtemp[_full]`, `g_file_open_tmp`, `g_dir_make_tmp`), path builders/splitters, `g_file_read_link`, and current-directory helpers. `G_DEFINE_QUARK (g-file-error-quark, g_file_error)` defines the error domain.
- Dependencies/integration: uses `gstdio` wrappers for UTF-8-on-Windows file access, `glibintl` for translated messages, and is consumed by modules like `gdir` for error translation and filename display. Platform branches cover POSIX, Win32, and some Linux-specific optimizations (`fallocate`, `btrfs`, `fsync` handling).
- Risks: `g_file_set_contents()` is only best-effort atomic and explicitly has a Windows delete/rename race; `g_file_test()` is unsuitable for authorization/safety checks due to TOCTOU; temp-name generation is predictable time/counter based but relies on `O_EXCL`/mkdir exclusivity for safety; `g_get_current_dir()` uses a static cached max path length, which is simple but not synchronization-heavy.
- Study notes: two recurring patterns are “convert OS/native errors into `G_FILE_ERROR` with human-display filenames” and “preserve GLib filename encoding across Unix/Windows”; path helpers also encode nuanced Win32 rules such as UNC roots and mixed slash/backslash handling.
