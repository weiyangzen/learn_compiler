# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehi-diagnostics.s

Source group: `group-006740-bc0d78a15891`
Grouped report: `Docs/researches/groups/group-006740-bc0d78a15891_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/whilehi-diagnostics.s`
Negative test for `whilehi`. It asserts register-width rejection and invalid predicate register formatting using `llvm-mc` diagnostic matching.

Integration role: parser/diagnostic coverage for another SVE2 while-compare mnemonic. Risk: error text brittleness is high because the checks match full diagnostic wording.
