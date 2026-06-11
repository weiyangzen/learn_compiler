# Research: sources/llvm-project/llvm/test/MC/ELF/cfi-signal-frame.s

Source group: `group-006913-2f3a25ae86df`
Grouped report: `Docs/researches/groups/group-006913-2f3a25ae86df_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/cfi-signal-frame.s`
Checks that `.cfi_signal_frame` causes a distinct CIE augmentation (`zRS`) and results in separate FDE/CIE records for signal and non-signal procedures. Important integration role: signal-frame unwinding metadata changes are encoded at the CIE level.
