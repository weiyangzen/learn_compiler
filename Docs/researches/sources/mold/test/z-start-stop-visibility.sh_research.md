# Research: sources/mold/test/z-start-stop-visibility.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-start-stop-visibility.sh`
Purpose: checks `-z start-stop-visibility=` controls export visibility of synthetic `__start_hello/__stop_hello` symbols. Important symbols/config: default and `hidden` builds should omit them from dynsym; `protected` build should include them. Dependencies/integration: synthetic symbol ABI surface control. Risks/study notes: section name `hello` is chosen to trigger start/stop generation.
