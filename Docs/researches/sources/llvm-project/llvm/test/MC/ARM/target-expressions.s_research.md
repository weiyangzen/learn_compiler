# Research: sources/llvm-project/llvm/test/MC/ARM/target-expressions.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/target-expressions.s`
ARM-mode target-expression test for `:lower16:` / `:upper16:` and GNU `#:` variants with symbols, absolute constants, and parenthesized expressions. It also checks relocation emission for symbol-bearing cases (`R_ARM_MOVW_ABS_NC`, `R_ARM_MOVT_ABS`) while constant cases print normalized numeric expressions. This file is the main reference for MOVW/MOVT operand-expression syntax support.
