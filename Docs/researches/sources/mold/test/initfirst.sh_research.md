# Research: sources/mold/test/initfirst.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/initfirst.sh`
Purpose: verifies `-z initfirst` sets the `INITFIRST` dynamic flag on a DSO. Important symbols/config: shared `b.so`, `readelf --dynamic` must show `Flags:.*INITFIRST`. Dependencies/integration: metadata-only test. Risks/study notes: no runtime ordering exercised.
