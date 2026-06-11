# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-5.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/register-files-5.s`
Large YMM-heavy block headed by `vdivps` and then many `vaddps` results spread across `%ymm1`-`%ymm15`. It is the strongest FP PRF pressure test in the set: max used mappings hits `64`, RCU stalls appear, and wait times show deep queues behind the divide and wide destination fan-out.
