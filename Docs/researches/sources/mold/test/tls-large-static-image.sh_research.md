# Research: sources/mold/test/tls-large-static-image.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/tls-large-static-image.sh`
Purpose: tests large static TLS images in a normal executable. Important symbols/config: `_Thread_local int x[] = {1,2,3,[10000]=5}`, main prints selected elements including zero-filled gap. Dependencies/integration: TLS image sizing/zero-fill. Risks/study notes: large sparse TLS array stresses layout and initialization.
