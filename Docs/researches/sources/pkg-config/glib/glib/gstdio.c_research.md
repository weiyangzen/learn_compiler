# Research: sources/pkg-config/glib/glib/gstdio.c

Source group: `group-007622-433301fed758`
Grouped report: `Docs/researches/groups/group-007622-433301fed758_research.md`

## `sources/pkg-config/glib/glib/gstdio.c`
- Purpose: portability wrappers for pathname-based libc/syscall APIs and for `close()`, with Windows UTF-8 path conversion and selective Unix EINTR handling.
- Important symbols: wrappers like `g_access`, `g_open`, `g_stat`, `g_fopen`, `g_utime`, and `g_close`. On Windows they translate UTF-8 to UTF-16 and preserve `errno`; on Unix many just forward directly.
- Dependencies: platform headers, `g_utf8_to_utf16()`, `g_path_is_absolute()`, `g_path_skip_root()`, `g_free()`, `g_set_error_literal()`, `g_file_error_from_errno()`.
- Integration role: normalizes file/path behavior for the rest of GLib. `gspawn.c` uses `g_close()` to avoid unsafe retry behavior on `close()`.
- Risks: Windows file descriptors and `FILE*` are CRT-specific, so handles returned here are only safe with the same C runtime; `g_stat()` on Windows trims trailing separators except for roots; many Unix wrappers do not retry on `EINTR`, except `g_open()`.
- Study notes: `g_close()` intentionally treats `EINTR` as success, matching modern Unix guidance that retrying `close()` can close the wrong reused fd; the implementation file defines `G_STDIO_NO_WRAP_ON_UNIX` so actual wrapper functions are compiled even though the public header may macro-map names on Unix.
