# Research: sources/mold/test/version-script13.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script13.sh`
Purpose: verifies exact local name matches do not overmatch prefixes. Important symbols/config: script localizes `foo` only; `foobar` stays exported, `foo` is hidden. Dependencies/integration: exact vs glob behavior. Risks/study notes: important for intuitive script matching.
