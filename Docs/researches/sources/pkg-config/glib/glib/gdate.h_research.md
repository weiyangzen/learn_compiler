# Research: sources/pkg-config/glib/glib/gdate.h

Source group: `group-007612-8c76a73ba55d`
Grouped report: `Docs/researches/groups/group-007612-8c76a73ba55d_research.md`

## `sources/pkg-config/glib/glib/gdate.h`
- Purpose: public declaration of the `GDate` type and its day-level calendar API.
- Important symbols: public bitfield `struct _GDate`, scalar aliases `GTime`, `GDateYear`, `GDateDay`, enums `GDateDMY`, `GDateWeekday`, `GDateMonth`, and invalid sentinels like `G_DATE_BAD_JULIAN`.
- API surface: creation/free, validation, field access, parsing/setters, arithmetic, week/day helpers, comparison/clamping/ordering, and `g_date_strftime()`.
- Configuration/ABI: `GTime` is deprecated in favor of `time_t`; deprecated compatibility macros alias old accessor names to newer `g_date_get_*` functions.
- Dependencies: `time.h`, `glib/gtypes.h`, `glib/gquark.h`, plus GLib feature/visibility macros.
- Integration role: stable public contract for old-style date-only logic used across GLib consumers.
- Risks: the struct is publicly visible but explicitly unsafe to manipulate directly because either cached representation may be invalid; bitfield layout is ABI-sensitive and compiler-dependent, so the API contract is stronger than the raw layout suggests.
- Study notes: unlike newer `GDateTime`, this header is strictly about whole-day arithmetic and locale-facing formatting/parsing.
