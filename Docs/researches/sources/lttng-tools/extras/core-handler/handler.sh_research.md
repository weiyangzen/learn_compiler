# Research: sources/lttng-tools/extras/core-handler/handler.sh

Source group: `group-007310-efafde595b0d`
Grouped report: `Docs/researches/groups/group-007310-efafde595b0d_research.md`

## `sources/lttng-tools/extras/core-handler/handler.sh`
Core-pattern handler script: if a root-owned `lttng-sessiond` is running, it triggers `lttng snapshot record`, then saves the incoming core image from stdin to `/tmp/lttng/core/core.$pid`. Dependencies are `pgrep`, `mkdir`, `cat`, an external `LTTNG_BIN`, and Linux core-pattern argument conventions. Risks are root-only assumptions, fixed `/tmp` paths, no quoting on some expansions, silent snapshot failures, and potential large-file/stdin handling issues.
