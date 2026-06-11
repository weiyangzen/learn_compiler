# Research: sources/llvm-project/llvm/test/MC/ARM/vldm-vstm-diags.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/vldm-vstm-diags.s`
Purpose: negative operand-shape tests for `vldm`/`vstm`, covering bad base register, bad register list type, mixed `s`/`d` lists, and D16 vs D32 range diagnostics. Important configuration is default vs `-mattr=-d32`. Integration role is matcher near-miss quality for vector register list instructions.
