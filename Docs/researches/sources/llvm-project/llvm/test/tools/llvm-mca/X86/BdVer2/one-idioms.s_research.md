# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/one-idioms.s

Source group: `group-007090-96095644bbe1`
Grouped report: `Docs/researches/groups/group-007090-96095644bbe1_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BdVer2/one-idioms.s`
Purpose: documents “one idioms” (`pcmpeq*`, `vpcmpeq*`) that break dependencies like zero idioms but still consume execution resources. Important symbols are the mixed MMX/XMM/VEX compare-equals ops, `-register-file-stats`, and the explicit `FIXME` stating llvm-mca handling is currently broken. Integration role is both behavior regression and bug documentation; risk is that checks intentionally encode today’s imperfect model and will need churn when fixed.
