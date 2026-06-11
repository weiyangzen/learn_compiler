# Research: sources/mold/test/lto-dso.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-dso.sh`
Purpose: verifies LTO can produce shared-library exports. Important symbols/config: `foo` compiled with `-flto -fPIC`; `nm -D` must show `T foo` or `D foo` on PPC64V1. Dependencies/integration: shared-library LTO pipeline. Risks/study notes: PPC64 function descriptors require special expectation.
