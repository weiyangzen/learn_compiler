# Research: sources/pkg-config/glib/glib/gmappedfile.h

Source group: `group-007616-85fd725b4fe1`
Grouped report: `Docs/researches/groups/group-007616-85fd725b4fe1_research.md`

## `sources/pkg-config/glib/glib/gmappedfile.h`
- **Purpose:** Public declaration of the mapped-file API.
- **Important symbols:** Opaque `GMappedFile`; constructors from filename and fd; `g_mapped_file_get_length()`, `g_mapped_file_get_contents()`, `g_mapped_file_get_bytes()`, `g_mapped_file_ref/unref()`, deprecated `g_mapped_file_free()`.
- **Dependencies/integration:** Includes `gbytes.h` and `gerror.h`; installable header guarded for inclusion via `<glib.h>`.
- **Risks:** Contents pointer is raw mapped memory, not guaranteed NUL-terminated. The deprecated `g_mapped_file_free()` remains for compatibility.
- **Study notes:** API annotations show ownership and versioning, especially `g_mapped_file_get_bytes()` added in 2.34 and deprecation of manual free in favor of refcounted unref.
