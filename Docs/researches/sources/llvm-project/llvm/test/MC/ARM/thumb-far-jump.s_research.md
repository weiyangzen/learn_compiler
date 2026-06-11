# Research: sources/llvm-project/llvm/test/MC/ARM/thumb-far-jump.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb-far-jump.s`
Object relocation test around far Thumb calls. The first `bl end` is close enough to resolve locally even across `.space 8192`, while `bl main2` in another function must retain `R_ARM_THM_CALL`. Integration role is branch relaxation and relocation retention for inter-function calls.
