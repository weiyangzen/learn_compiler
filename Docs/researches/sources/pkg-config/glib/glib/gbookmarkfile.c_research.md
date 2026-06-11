# Research: sources/pkg-config/glib/glib/gbookmarkfile.c

Source group: `group-007611-f4169debe4d7`
Grouped report: `Docs/researches/groups/group-007611-f4169debe4d7_research.md`

## `sources/pkg-config/glib/glib/gbookmarkfile.c`
- Full implementation of `GBookmarkFile`: parses, stores, mutates, and serializes XBEL-based desktop bookmark files with freedesktop bookmark metadata, applications, groups, icons, privacy flag, and timestamps.
- Important symbols: internal structs `BookmarkAppInfo`, `BookmarkMetadata`, `BookmarkItem`, `_GBookmarkFile`; parser state machine (`STATE_*` enum, `ParseData`, `markup_parser`); serializers `bookmark_*_dump()`; public mutators/accessors like `g_bookmark_file_set_app_info()` and `g_bookmark_file_move_item()`.
- Dependencies/config: built on many GLib subsystems (`GMarkup`, `GHashTable`, `GList`, `GString`, `GSlice`, file utils, shell quoting/unquoting, time helpers, errors/quarks); XML namespaces are tracked manually in `map_namespace_to_name()`.
- Integration role: higher-level document model for freedesktop bookmark interchange, backed by a list for stable output order plus a hash table for URI/app lookup speed.
- Risks/study notes: parser namespace handling is explicitly a simplified, non-conformant approximation; bookmarks without registered applications are silently skipped on serialization; `g_bookmark_file_set_groups()` documents `groups == NULL` as valid but hard-fails on `groups != NULL`; `g_bookmark_file_get_mime_type()` only errors when metadata is absent, not when metadata exists but `mime_type` is still `NULL`; serialization mutates state by defaulting `icon_mime`; path search in `find_file_in_data_dirs()` generates candidates and relies on load failure rather than explicit existence checks.
