# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-3.s

Source group: `group-007099-019e3c23175f`
Grouped report: `Docs/researches/groups/group-007099-019e3c23175f_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/read-advance-3.s`
Run with `-dispatch=3`, this mixes an integer add, a memory add to the same destination, and an independent add. It studies how read-advance interacts with wider dispatch and independent work; the notable risk is that small scheduler policy shifts can alter the queue timing without changing total cycles much.
