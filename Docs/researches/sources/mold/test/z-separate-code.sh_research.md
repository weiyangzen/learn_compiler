# Research: sources/mold/test/z-separate-code.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-separate-code.sh`
Purpose: tests separate-code/load-segment layout modes. Important symbols/config: executables linked with `-z separate-loadable-segments`, `-z separate-code`, and `-z noseparate-code`; all must run. Dependencies/integration: segment layout policy. Risks/study notes: musl is skipped for `noseparate-code` compatibility reasons.
