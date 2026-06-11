# Research: sources/lttng-modules/include/lttng/string-utils.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/string-utils.h`
Declaration-only helper API for star-glob pattern detection and matching. It supports direct string matching and callback-based character access.
Important symbols are `strutils_is_star_glob_pattern`, `strutils_is_star_at_the_end_only_glob_pattern`, and the two `strutils_star_glob_match*` functions. There are no visible dependencies besides `size_t`/`bool` from ambient includes. Since implementations are absent, study should focus on where callback-based matching is needed to avoid materializing strings.
