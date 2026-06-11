# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/long-section-name.yaml

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/long-section-name.yaml`
- Purpose: Minimal COFF object with a section and symbol both named `LongSectionName`, used to validate long section-name handling. It avoids all other complexity.
- Dependencies/integration/risk/study notes: Important pieces are the long `Name` and matching static symbol entry. This is a narrow formatting/parsing fixture, not an ABI-behavior fixture.
