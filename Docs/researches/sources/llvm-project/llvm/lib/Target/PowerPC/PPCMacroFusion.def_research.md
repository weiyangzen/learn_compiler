# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.def

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMacroFusion.def`
- Purpose: declarative table of PowerPC macro-fusion opcode pairs and associated subtarget feature gates.
- Important symbols/config:
  - `FUSION_FEATURE(TYPE, HAS_FEATURE, DEP_OP_IDX, OPSET1, OPSET2)` entries describe first-op set, second-op set, and optional data-dependency operand index.
  - Includes fusion families such as `AddiLoad`, `AddisLoad`, arithmetic/logical pairs, SHA3 rotate+xor, load+compare, wide-immediate construction, and zero-move branch pairs.
  - Appends `PPCBack2BackFusion.def`, so this file is an aggregation point.
- Dependencies:
  - Consumed by `PPCMacroFusion.cpp` with different macro definitions to build enums and feature tables.
- Integration role: central declarative source for scheduling fusion policy; backend behavior changes significantly by editing this file.
- Risks:
  - Comments encode semantic constraints not expressible in the macro arguments; those must stay synchronized with `checkOpConstraints`.
  - No include guard by design.
- Study notes:
  - `DEP_OP_IDX` convention assumes the producer def is operand 0 of the first instruction.
  - Several entries rely on alias opcodes (`MTSPR`, `RLDICR`, etc.) rather than only canonical mnemonics.
