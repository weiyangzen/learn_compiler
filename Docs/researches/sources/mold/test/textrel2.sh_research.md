# Research: sources/mold/test/textrel2.sh

Source group: `group-007382-ab45ee106887`
Grouped report: `Docs/researches/groups/group-007382-ab45ee106887_research.md`

## `sources/mold/test/textrel2.sh`
Purpose: checks PIE handling of text relocations, including RELR-packed relative relocations. Important symbols/config: function pointer `p` in `.text` points to `hello`; system-linked variants serve as control, mold-linked PIEs with and without `-z pack-relative-relocs` must run. Dependencies/integration: textrel plus RELR path. Risks/study notes: several control/skip steps account for host toolchain variability.
