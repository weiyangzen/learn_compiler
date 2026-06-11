# Research: sources/lttng-modules/src/lttng-string-utils.c

Source group: `group-007308-be8d16c6f383`
Grouped report: `Docs/researches/groups/group-007308-be8d16c6f383_research.md`

## `sources/lttng-modules/src/lttng-string-utils.c`
Purpose: utility routines for star-only glob pattern detection and matching.

Important symbols/configuration: `strutils_is_star_glob_pattern()`, `strutils_is_star_at_the_end_only_glob_pattern()`, `strutils_star_glob_match()`, and callback-driven `strutils_star_glob_match_char_cb()`.

Dependencies: only basic types and compiler wrappers; no tracing-specific dependencies beyond exported header types.

Integration role: used by enabler matching in `lttng-events.c` to support wildcard tracepoint/syscall selection.

Risks: matcher only supports `*` and `\` escaping, not `?` or character classes; retry-based algorithm is correct for the supported grammar but behavior must not be generalized mentally to full glob syntax.

Study notes: `strutils_star_glob_match_char_cb()` is reusable because it operates via callbacks, not direct strings.
