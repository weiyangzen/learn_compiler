# Research: sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup-error2.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/t2-modified-immediate-fixup-error2.s`
Negative parser/selector test ensuring `mov` with `:upper16:` or `:lower16:` does not accidentally match the Thumb modified-immediate `mov` form. The expected diagnostics enumerate ARM-mode-only alternatives and immediate-range notes. Its role is to prevent ambiguous operand parsing between MOVW/MOVT-style expressions and modified immediates.
