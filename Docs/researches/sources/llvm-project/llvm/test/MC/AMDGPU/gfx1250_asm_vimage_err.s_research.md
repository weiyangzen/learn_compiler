# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vimage_err.s

Source group: `group-006806-ed2951a839a0`
Grouped report: `Docs/researches/groups/group-006806-ed2951a839a0_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vimage_err.s`
Purpose: negative tests for tensor LDS load/store operand rules. It validates that `r128` must stay unset, load/store `th:` domains are disjoint, `null` is not accepted in operand positions, and SGPR tuple alignment is enforced for destination/source and optional extra tuples. Dependencies are the asm diagnostic pipeline and precise column reporting. Integration role: captures semantic constraints for the new tensor instructions before backend or docs drift. Study note: the repeated alignment failures imply hardware-visible tuple packing rules that are easy to miss when adding parser aliases.
