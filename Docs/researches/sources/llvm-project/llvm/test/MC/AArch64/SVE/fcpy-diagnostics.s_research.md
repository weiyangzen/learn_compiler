# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/fcpy-diagnostics.s

Source group: `group-006730-28ecb008d421`
Grouped report: `Docs/researches/groups/group-006730-28ecb008d421_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/fcpy-diagnostics.s`
- Negative MC test for `fcpy` diagnostics under `llvm-mc -mattr=+sve`; validates parser/operand checking rather than encoding.
- Covers two failure classes: invalid predicate suffix (`p0/z` is rejected for this form) and out-of-domain FP immediates for `.h/.s/.d` predicated copies. `FileCheck` asserts exact error text such as `invalid operand for instruction` and `expected compatible register or floating-point constant`.
- Integration role is guarding assembler diagnostics for the predicated immediate form that aliases `fmov`. Risk: error strings are brittle and any diagnostic wording cleanup will require synchronized updates here.
