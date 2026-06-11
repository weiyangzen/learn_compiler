# Research: sources/pkg-config/glib/glib/gen-unicode-tables.pl

Source group: `group-007613-9656a14f8ff2`
Grouped report: `Docs/researches/groups/group-007613-9656a14f8ff2_research.md`

## `sources/pkg-config/glib/glib/gen-unicode-tables.pl`
- Purpose: master Unicode-table generator for GLib character properties, decompositions, composition, line-break classes, special casing, and casefolding.
- Important symbols/config: supports `-decomp` and `-both`; scans a directory for `UnicodeData*.txt`, `LineBreak*.txt`, `SpecialCasing*.txt`, `CaseFolding*.txt`, and `CompositionExclusions*.txt`; emits `gunichartables.h`, `gunidecomp.h`, `gunicomp.h`, and `gunibreak.h`.
- Dependencies/integration: core data structures are large Perl arrays keyed by codepoint; category mappings become `G_UNICODE_*` enums, break mappings become `G_UNICODE_BREAK_*`, and many tables are page-compressed in 256-codepoint chunks with deduplicated rows.
- Risks: memory-heavy and assumption-heavy; several outputs still require `guint16` storage and explicitly `die` if composition/casefold data grows beyond BMP-era assumptions; ignores conditional special casing in data files and expects those to be handled in C code.
- Study notes: notable design tricks are the split around `0xE0000` to skip huge empty ranges, encoding special-case offsets above `0x1000000`, recursive canonical/compat decomposition expansion, and composition-table generation based on decomposed pairs after exclusion filtering.
