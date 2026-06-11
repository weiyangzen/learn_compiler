# Research: sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/win64-unwind.exe.coff-x86_64.asm

Source group: `group-007185-37eb4be67e7e`
Grouped report: `Docs/researches/groups/group-007185-37eb4be67e7e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-objdump/COFF/Inputs/win64-unwind.exe.coff-x86_64.asm`
- Purpose: Handwritten x86_64 COFF assembly exercising Windows SEH unwind directives, including frame setup, register/XMM saves, chained/split epilogues, small functions, and large stack allocations. It is a source generator for unwind-info decoding tests.
- Dependencies/integration/risk/study notes: Important directives are `.seh_proc`, `.seh_pushframe`, `.seh_stackalloc`, `.seh_savereg`, `.seh_savexmm`, `.seh_setframe`, `.seh_handler`, `.seh_splitchained`, and `.seh_endproc`. Study this to understand how assembler directives map to `.pdata`/`.xdata` unwind encoding.
