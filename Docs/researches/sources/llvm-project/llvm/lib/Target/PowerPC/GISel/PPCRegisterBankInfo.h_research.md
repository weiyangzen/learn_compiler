# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBankInfo.h

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCRegisterBankInfo.h`
- Purpose: declares the PowerPC register-bank model and helper APIs around generated bank metadata.
- Important symbols: `PPCGenRegisterBankInfo`, `PartialMappingIdx`, `getValueMapping`, `getCopyMapping`, and the final `PPCRegisterBankInfo` overrides.
- Integration: bridges TableGen-produced bank structures with handwritten mapping heuristics.
- Study notes: the private helpers around FP-constraint inference show that bank choice sometimes depends on recursive use/def inspection, not just operand type.
