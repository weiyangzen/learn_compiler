# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecb.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqdecb.s`
Positive encode/decode test for scalar `uqdecb` in 32-bit and 64-bit forms plus aliases like omitted `all`/`mul #1`. The RUN matrix checks assembly with `+sve` and `+sme`, feature-disabled rejection, objdump round-tripping, and `<unknown>` disassembly without SVE; study notes are the pattern/immediate space (`pow2`, `vl*`, `#14..#28`) and how it flips encoding bytes.
