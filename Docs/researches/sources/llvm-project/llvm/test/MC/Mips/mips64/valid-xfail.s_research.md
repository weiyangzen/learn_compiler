# Research: sources/llvm-project/llvm/test/MC/Mips/mips64/valid-xfail.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64/valid-xfail.s`
Purpose: catalog of instructions that ought to assemble for `mips64` but currently do not.
Important symbols/configuration: `XFAIL: *`; `CHECK-NOT: encoding`; includes paired-single FP, MDMX/vector-ish ops, and some CP0 forms.
Dependencies/integration: serves as implementation backlog for MC layer coverage.
Risks: stale XFAIL lists can hide real progress or regressions if not maintained.
Study notes: many missing items overlap later `r2/r3/r5` XFAIL files, showing long-standing gaps rather than revision-specific issues.
