# Research: sources/llvm-project/llvm/test/MC/COFF/eh-frame.s

Source group: `group-006912-7917a35bf882`
Grouped report: `Docs/researches/groups/group-006912-7917a35bf882_research.md`

## `sources/llvm-project/llvm/test/MC/COFF/eh-frame.s`
Purpose: checks that `.cfi_startproc/.cfi_endproc` on i686 COFF produce a `.eh_frame` section with expected flags. Important symbol is `_main`; integration is CFI-to-COFF section emission, and the study note is that COFF still carries `.eh_frame` as initialized read-only data here.
