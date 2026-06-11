# Research: sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/aix.yaml

Source group: `group-007192-76c02df5782a`
Grouped report: `Docs/researches/groups/group-007192-76c02df5782a_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/XCOFF/aix.yaml`
Purpose: baseline XCOFF parse/dump test for both 32-bit and 64-bit magic numbers. Important symbols/config: two sections with relocations, two symbols with `AUX_CSECT`, and architecture-specific file offsets plus 32/64-bit auxiliary layout differences (`SectionOrLength` vs `SectionOrLengthLo/Hi`). Integration role: verifies `obj2yaml`’s XCOFF structural decoding across widths. Risk/study note: offset expectations are format-width-sensitive, so this is a good reference for header-size effects.
