# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/adr-diagnostics.s

Source group: `group-006728-a7fd25e27aa4`
Grouped report: `Docs/researches/groups/group-006728-a7fd25e27aa4_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/adr-diagnostics.s`
Negative test for SVE `adr` vector addressing forms, exercising illegal element pairings, missing shift immediates, and invalid `lsl/uxtw/sxtw` combinations by width, plus movprfx unpredictability. The file effectively documents that `.s` accepts only `lsl`, while `.d` additionally accepts `uxtw/sxtw` with restricted shift amounts.
