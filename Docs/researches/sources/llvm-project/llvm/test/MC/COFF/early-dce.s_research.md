# Research: sources/llvm-project/llvm/test/MC/COFF/early-dce.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/early-dce.s`
Purpose: ensures unused non-text sections are eliminated in a minimal debug-enabled COFF object. Important content is only `.rdata` with `data:` and the `llvm-readobj -S --symbols` check that only `.text` remains; integration is early dead-section elimination in MC/object writing, with risk around debug mode keeping otherwise-empty sections alive.
