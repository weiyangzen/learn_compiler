# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/fminp.s`
Purpose: positive encode/decode coverage for `fminp` with legal `movprfx` usage. The file locks down representative encodings for `.h/.s/.d` and the fallback to `<unknown>` without SVE2. Integration role is standard MC regression protection for pairwise FP ops. Study note: together with `fminnmp.s`, it separates plain min from NaN-minimizing min behavior at the opcode-table level.
