# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-bmi2.s

Source group: `group-007145-8547c50f7438`
Grouped report: `Docs/researches/groups/group-007145-8547c50f7438_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-bmi2.s`
Purpose is BMI2 coverage on Skylake for `bzhi`, `mulx`, `pdep`, `pext`, `rorx`, `sarx`, `shlx`, and `shrx`, again split across register and memory forms. The interesting symbols are the widened aliases (`mulxl`, `mulxq`, `pdepl`, `pextq`) and the checked uOp/latency/resource profiles. It integrates as a focused verifier for more specialized integer datapaths: `mulx` is visibly heavier than the rest, while `pdep/pext` are modeled with 3-cycle latency and port-1 execution. Risk/study note: these instructions are notoriously microarchitecture-specific, so this file is a likely hotspot when backend scheduling tables are retuned.
