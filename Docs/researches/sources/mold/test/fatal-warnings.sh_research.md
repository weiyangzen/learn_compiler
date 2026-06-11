# Research: sources/mold/test/fatal-warnings.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/fatal-warnings.sh`
Purpose: confirms `-fatal-warnings` turns linker warnings into failure. Important symbols/config: duplicate common `foo` with `-warn-common`; first link succeeds, second with `-fatal-warnings` fails. Dependencies/integration: warning policy regression. Risks/study notes: pairs with `no-warnings.sh` for precedence behavior.
