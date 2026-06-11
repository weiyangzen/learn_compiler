# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-lea.s

Source group: `group-007153-b6be957b35f4`
Grouped report: `Docs/researches/groups/group-007153-b6be957b35f4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeServer/resources-lea.s`
- Purpose: systematic sweep of `lea` addressing forms across destination widths, base/index choices, scales, and displacements (`0`, `-16`, `1024`).
- Important symbols/config: every case is expected to be identical: 1 uOp, 1-cycle latency, 0.5 throughput, pressure split evenly between ports 1 and 5.
- Dependencies/integration: validates assembler canonicalization of many address expressions and ensures the scheduler does not accidentally distinguish semantically equivalent `lea` forms.
- Risks/study notes: the file’s size is mainly to catch address-form normalization regressions. It explicitly shows this model does not care about displacement size or 32/64-bit base/index spelling here.
