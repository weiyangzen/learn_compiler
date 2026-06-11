# Research: sources/llvm-project/llvm/test/MC/ARM/arm-memory-instructions.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm-memory-instructions.s`
Purpose: broad ARM A32 memory-addressing regression test for `llvm-mc`, covering `ldr/str` families across immediate, register, pre/post-indexed, signed/unsigned byte/halfword, doubleword, and GNU alias forms. Important symbols/config: `_func`, local label `Lbaz`, `armv7-apple-darwin`, `-show-encoding`, and many `CHECK` lines asserting exact encodings and canonical printed syntax; dependencies/integration: MC ARM parser/printer, fixup formatting, and FileCheck; risks/study notes: several `FIXME` blocks show known coverage gaps for label/literal forms, and this file is especially useful for learning addressing-mode canonicalization like `#-0`, implicit `#0`, and post-index register shifts.
