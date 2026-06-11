# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2-mclass.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2-mclass.s`
Purpose: encodes M-profile `mrs`/`msr` system register forms for v6M and v7M, including naming differences like `apsr_nzcvq` only appearing on v7M checks. Important registers include `apsr`, `xpsr`, `msp`, `psp`, `primask`, and `control`. Risk: parser aliases are profile-dependent, so canonical spelling expectations matter.
