# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsTargetTransformInfo.cpp

Source group: `group-006540-d250497f2e3f`
Grouped report: `Docs/researches/groups/group-006540-d250497f2e3f_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsTargetTransformInfo.cpp`
- Purpose: provides MIPS-specific TTI hooks for div/rem legality and loop strength-reduction cost ordering.
- Important symbols/config: `hasDivRemOp` asks `TargetLowering` whether `SDIVREM`/`UDIVREM` is legal or custom for the computed `EVT`; `isLSRCostLess` prioritizes instruction count first, then register pressure with an extra penalty when base-register adds are needed in-loop.
- Dependencies/integration: consumed by LLVM optimization passes through `TargetTransformInfo`.
- Risks/study notes: this is intentionally small but semantically important; the custom LSR ordering can materially change induction-variable rewriting choices.
