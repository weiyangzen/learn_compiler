# Research: sources/mold/test/exception-multiple-ehframe.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/exception-multiple-ehframe.sh`
Purpose: regression for relocatable links when `.eh_frame` appears under inconsistent casing/names before merge. Important symbols/config: two C++ throwing objects; Perl rewrites `.eh_frame` ↔ `.EH_FRAME` around a relocatable link; final executable must unwind both `foo()` and `bar()`. Dependencies/integration: strong ABI/debug-unwind coverage. Risks/study notes: case-munging implies prior bug in section recognition/merge logic.
