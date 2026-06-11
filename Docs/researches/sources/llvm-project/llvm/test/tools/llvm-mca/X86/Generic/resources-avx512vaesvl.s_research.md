# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vaesvl.s

Source group: `group-007109-d7ceb5707390`
Grouped report: `Docs/researches/groups/group-007109-d7ceb5707390_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vaesvl.s`
Purpose: the VL companion to the VAES ZMM test, covering XMM and YMM forms of the same four AES round instructions. Important symbols are the width split (`%xmm*` and `%ymm*`), register and memory-source variants, and the resource-pressure tables showing the same per-instruction port mix as the ZMM file but doubled overall because more cases are listed. Dependencies/integration are unchanged: `llvm-mca` output is pinned with `FileCheck` for the Generic X86 scheduler model. Risks: this file is largely repetitive and easy to desynchronize from the ZMM version if one side is regenerated or edited incorrectly. Study notes: width does not affect modeled reg-reg latency/throughput here; both XMM and YMM memory-source forms stay at 3 uOps / 13 cycles, implying the generic model treats VAES VL widths equivalently.
