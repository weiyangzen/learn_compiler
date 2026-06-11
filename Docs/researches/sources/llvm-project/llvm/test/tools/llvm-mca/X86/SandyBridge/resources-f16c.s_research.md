# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-f16c.s

Source group: `group-007132-ac200c07026a`
Grouped report: `Docs/researches/groups/group-007132-ac200c07026a_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SandyBridge/resources-f16c.s`
- Purpose: validates F16C conversion instructions `vcvtph2ps` and `vcvtps2ph`.
- Important configuration: although stored under `SandyBridge`, the `RUN` line uses `-mcpu=ivybridge`, which is the notable visible requirement because F16C is modeled on Ivy Bridge here. The checks cover XMM/YMM register and memory forms, store forms, and immediate rounding control for `vcvtps2ph`.
- Dependencies and integration: depends on llvm-mca’s Ivy Bridge schedule model, AT&T syntax parsing for immediate operands, and FileCheck matching of load/store flags and resource usage.
- Risks: directory name and CPU target differ, so this file is easy to misread as Sandy Bridge coverage. The test surface is intentionally narrow, so it verifies conversion timing/resource data but not broader F16C interactions.
- Study notes: compared with ordinary FP moves/conversions, `vcvtps2ph` is modeled as heavier and involves both integer/FP ports plus store pressure for memory destinations; `vcvtph2ps` memory YMM form adds an extra uOp over the register form.
