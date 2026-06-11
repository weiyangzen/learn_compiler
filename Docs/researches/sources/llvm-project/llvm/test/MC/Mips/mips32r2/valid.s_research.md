# Research: sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid.s

Source group: `group-006925-69a2c75b1adf`
Grouped report: `Docs/researches/groups/group-006925-69a2c75b1adf_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips32r2/valid.s`
Major positive corpus for MIPS32r2: beyond MIPS32 coverage it checks `di/ei`, `jr.hb/jalr.hb`, indexed FP memory (`ldxc1/luxc1/lwxc1/...`), fused FP arithmetic, `mfhc1/mthc1`, `pause`, `rdhwr`, reciprocal/rsqrt, `rotr/rotrv`, `seb/seh`, `wsbh`, and `synci`. Important visible quirks are `rdhwr` printing bracketed by `.set push/.set mips32r2/.set pop`, many explicit `MCInst` names, and the shared `%hi/%lo(g_8)` relocation block; this file is the main integration reference for r2 feature enablement and printer behavior.
