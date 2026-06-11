# Research: sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-move.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Basic/Float/f-move.s`
Covers FP moves between FP regs, GPRs, FCSRs, and condition-code registers. Important symbols are `movgr2fr.w`, `movfr2gr.s`, `movgr2fcsr`, `movfcsr2gr`, `movfr2cf`, `movcf2fr`, `movgr2cf`, and `movcf2gr`; it integrates as register-class crossing coverage. Risk is the large alias/register-class surface; study by transfer direction.
