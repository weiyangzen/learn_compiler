# Research: sources/llvm-project/llvm/test/MC/LoongArch/Misc/numeric-reg-names.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Misc/numeric-reg-names.s`
Purpose: validates numeric register-name printing for general-purpose and floating-point registers under `--loongarch-numeric-reg` / `-M numeric`. The sample instructions cover the full named GPR set and all FP aliases, mapping them to `$rN` and `$fN`. Role: regression test for alternate register printers rather than instruction semantics. Risk/study note: it checks formatting only; encoding correctness is incidental.
