# Research: sources/mold/test/z-max-page-size.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/z-max-page-size.sh`
Purpose: validates `-z max-page-size` via both comma and concatenated spellings, with and without separate-loadable-segments. Important symbols/config: page sizes `65536` and `1048576`; program headers must show matching alignment. Dependencies/integration: segment alignment/layout control. Risks/study notes: complements simpler large-page runtime tests.
