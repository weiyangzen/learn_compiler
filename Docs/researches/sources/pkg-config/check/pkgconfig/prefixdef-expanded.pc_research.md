# Research: sources/pkg-config/check/pkgconfig/prefixdef-expanded.pc

Source group: `group-007609-a7c62006f075`
Grouped report: `Docs/researches/groups/group-007609-a7c62006f075_research.md`

## `sources/pkg-config/check/pkgconfig/prefixdef-expanded.pc`
Purpose: relocation fixture with already-expanded path fields; important fields are literal `/reloc/lib` and `/reloc/include` instead of `${prefix}` references. Dependencies: none; integration role is testing prefix override when variables are expanded before use. Risks/study notes: contrasts with `prefixdef.pc` to verify rewrite heuristics.
