# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/cmpxchg-read-advance.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/cmpxchg-read-advance.s`
Multi-region test using `# LLVM-MCA-BEGIN/END` to compare `cmpxchgq`, locked `cmpxchgq`, `cmpxchg8b`, and `cmpxchg16b` variants against nearby `imul` producers. It fixes uOps/latency/resource numbers and timeline behavior for these implicit-operand instructions, especially around lock cost and operand-read timing; risk is broad output sensitivity because eight regions must remain aligned.
