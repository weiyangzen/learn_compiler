# Research: sources/mold/test/empty-file.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/empty-file.sh`
Purpose: checks an empty version script file is accepted and does not break linking. Important symbols/config: empty `$t/b.script` passed to `--version-script`; executable still runs. Dependencies/integration: parser robustness test. Risks/study notes: useful for build systems that generate optional scripts.
