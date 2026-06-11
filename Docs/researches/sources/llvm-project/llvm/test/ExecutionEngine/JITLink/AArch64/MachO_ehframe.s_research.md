# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ehframe.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/MachO_ehframe.s`
Purpose: Mach-O `.eh_frame` splitting test with LSDA and personality references. The throwing `_main` builds `__TEXT,__eh_frame` and `__TEXT,__gcc_except_tab`; integration validates JITLink’s record splitting, FDE-to-CIE edges, PC-begin edges, LSDA edges, and keep-alive behavior. Risk: dense unwind metadata makes this a high-signal regression fixture.
