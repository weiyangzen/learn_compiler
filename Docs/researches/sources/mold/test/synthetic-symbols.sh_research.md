# Research: sources/mold/test/synthetic-symbols.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/synthetic-symbols.sh`
Purpose: extensive regression for linker-synthesized symbols and their precedence over user-defined names. Important symbols/config: checks `__ehdr_start`, `__executable_start`, `__dso_handle`, `_end/end`, `_etext/etext`, `_edata/edata`, and `__start_foo/__stop_foo`; second half defines conflicting user symbols and verifies some are overridden while plain aliases like `end`/`etext` remain user data. Dependencies/integration: central synthetic-symbol behavior test. Risks/study notes: especially useful for ABI/tooling consumers relying on these well-known symbols.
