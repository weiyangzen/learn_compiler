# Research: sources/lttng-modules/src/lttng-context-hostname.c

Source group: `group-007307-1ddc7d8ea06e`
Grouped report: `Docs/researches/groups/group-007307-1ddc7d8ea06e_research.md`

## `sources/lttng-modules/src/lttng-context-hostname.c`
- Purpose: records the UTS nodename as a fixed-size text array.
- Important symbols: `LTTNG_HOSTNAME_CTX_LEN`, `hostname_record`, `hostname_get_value`.
- Dependencies/integration: reads `current->nsproxy->uts_ns->name.nodename`; field type is `array_text`, not sequence/string.
- Risks/study notes: on missing `nsproxy`, record path writes zero-filled bytes while get-value returns `""`; fixed-length encoding may include trailing NUL/padding.
