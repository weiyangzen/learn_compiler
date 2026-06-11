# Research: sources/mold/test/version-script9.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/version-script9.sh`
Purpose: ensures empty `extern "C++" {}` blocks in version scripts do not break ordinary symbol assignments. Important symbols/config: script `VER1 { extern "C++" {}; foo; };`; `foo` should get `@@VER1`. Dependencies/integration: parser robustness around empty language blocks. Risks/study notes: low-level syntax corner case.
