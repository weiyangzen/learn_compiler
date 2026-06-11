# Research: sources/pkg-config/glib/glib/gdir.c

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gdir.c`
- Purpose: wraps platform directory iteration (`opendir/readdir` or `_wopendir/_wreaddir`) behind GLib filename-encoding rules.
- Important symbols/config: `_GDir` stores either `DIR *` or `_WDIR *`; private helpers `g_dir_open_with_errno()` and `g_dir_new_from_dirp()` support lower-level integration; Win32 compatibility aliases remap to UTF-8 entry points.
- Dependencies/integration: uses `gconvert` for UTF-8/UTF-16 and locale conversion, `gfileutils` error mapping (`G_FILE_ERROR`, `g_file_error_from_errno()`), and `glib-private.h` for private declarations consumed elsewhere in GLib.
- Risks: `flags` are documented as reserved but not validated; Unix `g_dir_read_name()` returns libc-owned `dirent->d_name`, so lifetime ends at next read/close; Win32 stores names in a fixed `utf8_buf[FILENAME_MAX*4]`, so unusually long entries depend on that sizing being sufficient.
- Study notes: `"."` and `".."` are filtered in both platform branches; the old Win32 non-UTF-8 ABI is preserved via alternate wrapper definitions.
