# Research: sources/llvm-project/llvm/test/MC/Sparc/sparc-special-registers.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparc-special-registers.s`
Purpose: read/write encoding coverage for SPARC special registers. It validates `%y`, `%psr/%wim/%tbr`, `%fsr/%fq`, and the V8/V9-overloaded `%asr2`..`%asr6` names vs `%ccr/%asi/%tick/%pc/%fprs`; study note: the comments explicitly document a known gap where V8 still accepts V9 alternate names.
