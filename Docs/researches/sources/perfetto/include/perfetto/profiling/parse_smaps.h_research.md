# Research: sources/perfetto/include/perfetto/profiling/parse_smaps.h

Source group: `group-007463-962594506198`
Grouped report: `Docs/researches/groups/group-007463-962594506198_research.md`

## `sources/perfetto/include/perfetto/profiling/parse_smaps.h`
Header-only smaps parser intended to avoid linking extra Perfetto compilation units, especially for the ART plugin. Important pieces are `SmapsEntry`, `SmapsParserState`, `ParseSmaps`, `FindNthToken`, and `ParseSmapsLine`; parsing is line-based with `getline`, header detection by presence of `:`, and selected fields extracted via `sscanf`. Risks are permissive/partial parsing (`size_kb` etc. default to `-1`), callback-on-EOF behavior, and malformed-input handling being fairly minimal.
