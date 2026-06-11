# Research: sources/pkg-config/glib/glib/gchecksum.h

Source group: `group-007612-8c76a73ba55d`
Grouped report: `Docs/researches/groups/group-007612-8c76a73ba55d_research.md`

## `sources/pkg-config/glib/glib/gchecksum.h`
- Purpose: public API declaration for `GChecksum`.
- Important symbols: `GChecksumType` enum currently defines `G_CHECKSUM_MD5`, `G_CHECKSUM_SHA1`, `G_CHECKSUM_SHA256`, `G_CHECKSUM_SHA512`; `GChecksum` is opaque.
- API surface: lifecycle (`g_checksum_new/reset/copy/free`), streaming update/finalization (`g_checksum_update/get_string/get_digest`), digest size query (`g_checksum_type_get_length`), and one-shot helpers for raw data, strings, and `GBytes`.
- Dependencies: `glib/gtypes.h`, `glib/gbytes.h`, GLib availability macros, and `G_BEGIN_DECLS`/`G_END_DECLS`.
- Integration role: stable include-layer contract used by callers; implementation details stay private in `gchecksum.c`.
- Risks: enum may grow in future, so callers should not assume only four algorithms; API semantics around “closed after digest extraction” are behavioral contract, not visible in the type system.
- Study notes: direct inclusion is blocked unless through `<glib.h>` or during GLib compilation, reinforcing umbrella-header discipline.
