# Research: sources/llvm-project/llvm/test/ObjectYAML/MachO/data-in-code.yaml

Source group: `group-006987-99fdb399e8c0`
Grouped report: `Docs/researches/groups/group-006987-99fdb399e8c0_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/MachO/data-in-code.yaml`
Purpose: verify `LC_DATA_IN_CODE` plus structured `LinkEditData.DataInCode` dumping. Important symbols are entry `Offset`, `Length`, and `Kind`, with the rest of the file providing enough Mach-O/linkedit context for offsets to be meaningful; integration role is mapping the load command to the decoded data-in-code table. Risk/study note: the table is tiny here, so this is mainly an encoding reference rather than broad semantic coverage.
