# Research: sources/mold/test/lto-version-script.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/lto-version-script.sh`
Purpose: tests version scripts still control exports for LTO-built shared libraries. Important symbols/config: LTO object defines `foo` and `bar`, script exports only `foo`; `nm -D` must reflect that. Dependencies/integration: combines symbol internalization with version-script export policy. Risks/study notes: architecture-specific symbol-type handling on PPC64 again.
