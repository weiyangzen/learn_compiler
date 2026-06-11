# Research: sources/mold/test/visibility.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/visibility.sh`
Purpose: checks hidden archive symbols do not leak into a shared object’s dynsym. Important symbols/config: archive contains hidden `foo` and global `bar`; shared object built with consumer of `bar` should not export `foo`. Dependencies/integration: visibility filtering across archive extraction. Risks/study notes: simple ABI-surface control regression.
