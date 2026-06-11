# Research: sources/llvm-project/llvm/tools/llvm-dwarfdump/SectionSizes.cpp

Source group: `group-007201-b776dc06ead5`
Grouped report: `Docs/researches/groups/group-007201-b776dc06ead5_research.md`

## `sources/llvm-project/llvm/tools/llvm-dwarfdump/SectionSizes.cpp`
- Purpose: collects aggregate sizes of DWARF/debug sections and prints a human-readable size table with percentages.
- Important symbols: `calculateSectionSizes()` sums `SectionRef::getSize()` for `Section.isDebugSection()` into `SectionSizes`; `prettyPrintSectionSizes()` computes column widths and renders totals; `collectObjectSectionSizes()` is the public handler.
- Dependencies/integration: depends on `SectionSizes` from `llvm-dwarfdump.h`, `ObjectFile` section iteration, `WithColor` warning handler, and is selected by `--show-section-sizes` in `llvm-dwarfdump.cpp`.
- Risks/study notes: percentages divide by full object size, not only mapped sections; same-name debug sections are merged; archive-wide cumulative reporting is explicitly not implemented.
