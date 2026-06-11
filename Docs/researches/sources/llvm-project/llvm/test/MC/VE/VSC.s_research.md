# Research: sources/llvm-project/llvm/test/MC/VE/VSC.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/VSC.s`
Complex vector scatter/store family `vsc`, `vscu`, `vscl`, with `.nc` and `.ot` modifiers, scalar/immediate address controls, and optional mask. Dependencies are rich mixed-operand parsing plus mode-bit selection. Role is a key regression test for irregular vector memory syntax. Study note: `.nc` and `.ot` combine orthogonally, which this file explicitly exercises.
