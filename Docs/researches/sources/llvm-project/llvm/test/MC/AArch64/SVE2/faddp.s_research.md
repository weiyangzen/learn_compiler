# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/faddp.s

Source group: `group-006737-05ae7dc83b1c`
Grouped report: `Docs/researches/groups/group-006737-05ae7dc83b1c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/faddp.s`
Purpose: positive assembly/disassembly tests for `faddp` on `.h/.s/.d`, plus both predicated and unpredicated `movprfx` compatibility cases. Important configuration is the standard feature-gating matrix with explicit encoded bytes and unknown-disassembly checks. Integration role is to confirm opcode selection and MOVPRFX legality for pairwise FP ops; risk is brittleness to any change in textual formatting of predicates or prefixes. Study note: unlike some diagnostics files, this one demonstrates both legal `movprfx z31.d, p0/z, z6.d` and plain `movprfx z31, z6` prefixes before `faddp`.
