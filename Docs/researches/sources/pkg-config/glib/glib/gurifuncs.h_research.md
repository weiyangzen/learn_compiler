# Research: sources/pkg-config/glib/glib/gurifuncs.h

Source group: `group-007626-c5d6a96fc4d1`
Grouped report: `Docs/researches/groups/group-007626-c5d6a96fc4d1_research.md`

## `sources/pkg-config/glib/glib/gurifuncs.h`
- Purpose: public declarations and URI character-set macros for the implementation in `gurifuncs.c`.
- Important symbols/configuration: defines RFC 3986 delimiter macro groups (`G_URI_RESERVED_CHARS_GENERIC_DELIMITERS`, `...SUBCOMPONENT_DELIMITERS`, `...ALLOWED_IN_PATH_ELEMENT`, `...ALLOWED_IN_PATH`, `...ALLOWED_IN_USERINFO`) and declares the four public functions.
- Dependencies: guarded for inclusion only through `<glib.h>` or GLib compilation; uses `gtypes.h` and `GLIB_AVAILABLE_IN_ALL` ABI annotations.
- Integration role: establishes source-level API and caller-facing constants for choosing escape policies by URI component.
- Risks: macros are literal string fragments, so misuse is easy if callers combine the wrong allowed-character set for a component; header exposes only simple APIs, not a full URI object model.
- Study notes: compare these macros directly against the `reserved_chars_allowed` parameter in `g_uri_escape_string()` to see intended usage.
