# Research: sources/mold/test/trace-symbol.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/trace-symbol.sh`
Purpose: basic `-y/--trace-symbol` output regression. Important symbols/config: `a.o` references `foo`, `b.o` defines `foo`, `c.so` defines `baz`; log must show each reference/definition line. Dependencies/integration: trace diagnostics for both objects and DSOs. Risks/study notes: useful for debugging symbol resolution.
