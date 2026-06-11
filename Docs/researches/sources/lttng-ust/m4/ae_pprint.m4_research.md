# Research: sources/lttng-ust/m4/ae_pprint.m4

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/m4/ae_pprint.m4`
Purpose: local pretty-printing macros for `configure` output. Key symbols are `AE_PPRINT_INIT`, indent/tab-stop setters, property printers, and warning/error helpers; `AE_PPRINT_INIT` probes `tput`, terminal interactivity, and 256-color support before populating shell variables used by later macros. Dependencies are core Autoconf/M4 primitives plus runtime `tput`; integration role is purely UX for configure-time diagnostics, not feature detection. Risks/study notes: heavy mixing of M4-time substitution with shell-time evaluation means quoting is fragile, and boolean helpers expect shell expressions yielding `0/1`.
