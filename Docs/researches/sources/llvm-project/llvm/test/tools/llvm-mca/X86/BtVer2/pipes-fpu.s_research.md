# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/pipes-fpu.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/pipes-fpu.s`
Cross-pipeline resource test covering VALU, VIMUL/STC, FPA/FPM, and XMM vs YMM forms. The important symbols are the specific resource names (`JFPA`, `JFPM`, `JFPU0/1`, `JSTC`, `JVIMUL`, `JVALU0/1`) and the very long `vsqrtps` latencies, so this file is effectively a BtVer2 vector-pipe map.
