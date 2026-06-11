# Research: sources/mold/test/package-metadata.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/package-metadata.sh`
Purpose: tests emission and decoding of `.note.package` JSON metadata. Important symbols/config: plain JSON string and URL-escaped form should both appear as `{"foo":"bar"}`; invalid escape `foo%x` must error. Dependencies/integration: ELF note payload encoding/validation. Risks/study notes: metadata channel for supply-chain/build info.
