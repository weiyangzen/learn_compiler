# Research: sources/mold/test/version-script17.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script17.sh`
Purpose: tests version scripts applied to executables can hide globals, with and without `--undefined-version`. Important symbols/config: plain executable linked with DSO initially exports `foo`; script `{ local: *; global: xyz; };` plus `--undefined-version` hides it, and script `{ local: *; };` also hides it. Dependencies/integration: version-script-like symbol visibility control on executables. Risks/study notes: this is about export suppression, not DSO version nodes.
