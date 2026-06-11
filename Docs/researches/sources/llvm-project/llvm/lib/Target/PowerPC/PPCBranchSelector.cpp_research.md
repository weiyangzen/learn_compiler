# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCBranchSelector.cpp

Source group: `group-006546-975df2f114e5`
Grouped report: `Docs/researches/groups/group-006546-975df2f114e5_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCBranchSelector.cpp`
- Purpose: late MIR pass that expands out-of-range conditional branches into long-form sequences just before assembly emission.
- Important symbols/configuration: `BlockSizes` stores per-block estimated size plus padding contribution; `FirstImpreciseBlock` marks where offsets become conservative due to inline asm or uncertain alignment. `ComputeBlockSizes` pessimistically accounts for block alignment and prefixed instructions; `computeBranchSize` adds an extra safety margin when estimates can undershoot real distance.
- Integration role: iteratively rewrites `BCC`, `BC`/`BCn`, and `BDNZ`/`BDZ` variants into “invert condition, skip over unconditional `B`” sequences until no branch exceeds the 16-bit displacement range. `modifyAdjustment` recomputes padding after each rewrite wave.
- Dependencies: `PPCInstrInfo` for instruction size and prefixed-instruction detection, `PPCPredicates` for condition inversion, and the subtarget/function alignment model.
- Risks: logic is intentionally conservative, so it may over-expand. The initial offset logic must stay synchronized with ELFv2 entry prologue emission in `PPCLinuxAsmPrinter`. The pass requires `NoVRegs`, so it assumes fully lowered MIR.
- Study notes: the safety comment in `computeBranchSize` is important; the file is mostly about correctness under uncertain alignment, not just simple distance calculation.
