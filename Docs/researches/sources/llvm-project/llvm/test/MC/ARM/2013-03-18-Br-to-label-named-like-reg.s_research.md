# Research: sources/llvm-project/llvm/test/MC/ARM/2013-03-18-Br-to-label-named-like-reg.s

Source group: `group-006902-a5ceac068004`
Grouped report: `Docs/researches/groups/group-006902-a5ceac068004_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/2013-03-18-Br-to-label-named-like-reg.s`
- Purpose/config: parser regression where label `r1` must be treated as a symbol target in `bl r1`, not as the register operand form.
- Key coverage/integration/risk: tiny but important ambiguity test for identifier resolution in ARM assembly syntax.
