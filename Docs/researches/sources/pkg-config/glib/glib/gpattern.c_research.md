# Research: sources/pkg-config/glib/glib/gpattern.c

Source group: `group-007618-d121e82f7dcd`
Grouped report: `Docs/researches/groups/group-007618-d121e82f7dcd_research.md`

## `sources/pkg-config/glib/glib/gpattern.c`
Implements compiled glob-style matching for `*` and `?` over UTF-8 strings. `GPatternSpec` stores a canonicalized pattern, min/max byte lengths, and a match strategy enum (`G_MATCH_ALL`, `_TAIL`, `_HEAD`, `_TAIL`, `_EXACT`); `g_pattern_spec_new()` compresses wildcard runs and may reverse the pattern to optimize tail-heavy matching, while `g_pattern_ph_match()` does the recursive wildcard walk. Dependencies are GLib UTF-8 helpers and memory utilities. Risks: matching mixes bytewise comparisons with UTF-8-aware stepping, so correct `string_length` and reversed-string handling matter; worst-case wildcard recursion is the main algorithmic hotspot to study.
