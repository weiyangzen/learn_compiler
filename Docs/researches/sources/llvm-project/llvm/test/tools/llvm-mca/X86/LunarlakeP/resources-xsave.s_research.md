# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-xsave.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-xsave.s`
- Purpose: focused Lunarlake P regression for XSAVE-family system/state-management instructions.
- Important configuration: `RUN` uses `-instruction-tables` with `-mcpu=lunarlake`; coverage is intentionally small: `xgetbv`, `xrstor`, `xrstors`, `xsave`, `xsetbv`.
- Important symbols/data: checks show these are all side-effecting, high-uop instructions, with `xsave` especially expensive (`140` uOps, throughput `15.00`); resource checks validate pressure across Lunarlake ports and vector ports.
- Dependencies: `llvm-mca`, X86 instruction canonicalization, and the Lunarlake scheduler/resource model for privileged or architectural-state operations.
- Integration role: guards a narrow but important corner of architectural-state save/restore modeling that can easily regress independently from ordinary scalar/vector arithmetic.
- Risks/study notes: these instructions are rare and microcode-heavy, so model numbers are likely approximation-driven; even small backend policy changes can move many checked values at once.
