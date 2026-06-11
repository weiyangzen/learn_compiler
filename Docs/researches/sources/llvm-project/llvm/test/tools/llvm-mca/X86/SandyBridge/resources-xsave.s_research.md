# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-xsave.s

Source group: `group-007134-a44081bea728`
Grouped report: `Docs/researches/groups/group-007134-a44081bea728_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-xsave.s`
- Purpose: validates Sandy Bridge `llvm-mca` modeling for the small XSAVE/XGETBV/XSETBV instruction family.
- Important configuration: `llvm-mca -instruction-tables` on `-mcpu=sandybridge`; checks assert that `xgetbv`, `xrstor`, `xrstors`, `xsave`, and `xsetbv` each decode to one uOp with 100-cycle latency/0.33 throughput and side-effect flag `U`.
- Important symbols/data: the resource table shows identical port usage (`SBPort0`, `SBPort1`, `SBPort5`) for all five instructions despite load/store flags on the memory forms, so this is mostly verifying the scheduling-model summary rather than nuanced execution behavior.
- Dependencies/integration: tied to X86 mnemonic parsing, Sandy Bridge scheduling definitions, `llvm-mca`, and `FileCheck`.
- Risks: because all expectations are uniform and synthetic-looking, any future refinement of these instructions from placeholder modeling to more detailed modeling will break the whole file at once.
- Study notes: this is a narrow sanity test for privileged/state-management instructions, complementary to the much broader x87 and AVX resource suites.
