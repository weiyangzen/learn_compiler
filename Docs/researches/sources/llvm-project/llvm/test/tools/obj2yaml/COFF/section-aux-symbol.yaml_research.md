# Research: sources/llvm-project/llvm/test/tools/obj2yaml/COFF/section-aux-symbol.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/COFF/section-aux-symbol.yaml`
Purpose: exercises COFF section auxiliary symbol dumping for many `.CRT$...` subsection symbols with `SectionDefinition` aux records. Important symbols are the ordered `.CRT$X*` names and aux fields `Length`, `NumberOfRelocations`, and `NumberOfLinenumbers`; integration role is verifying obj2yaml decodes static section symbols plus aux data precisely, with risk around subsection ordering, relocation counts, or omitted aux blocks.
