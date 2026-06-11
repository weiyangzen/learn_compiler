# Research: sources/mold/test/z-nodefaultlib.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-nodefaultlib.sh`
Purpose: checks `-z nodefaultlib` sets the `NODEFLIB` dynamic flag. Important symbols/config: hello-world executable, `readelf --dynamic` must show `Flags:.*NODEFLIB`. Dependencies/integration: metadata-only hardening/loader-policy flag. Risks/study notes: no runtime behavior asserted.
