# Research: sources/mold/test/version-script8.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script8.sh`
Purpose: wildcard `?` matching in version scripts. Important symbols/config: `?oo` matches `foo`, `b?r` matches `bar`, while `baz` stays hidden due to `local: *`. Dependencies/integration: single-character glob behavior. Risks/study notes: another matcher coverage point.
