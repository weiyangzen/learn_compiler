# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vpclmulqdq.s

Source group: `group-007110-834068a88f86`
Grouped report: `Docs/researches/groups/group-007110-834068a88f86_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-avx512vpclmulqdq.s`
Purpose: checks generic resource modeling for AVX-512 `vpclmulqdq` on ZMM, both register and memory-source forms with an immediate control byte. Important expected data: register form is `1 uOp / 14 cyc / 6.00 RT`, memory form `1 uOp / 20 cyc / 5.67 RT`, with heavy shared pressure on SBPort0/1/5 and load traffic only for the memory case. Integration role: protects the carry-less multiply scheduler model, which is expensive and atypical compared with ordinary vector ALU ops. Risk: because the test covers only one immediate and one width, it verifies scheduling/printing stability rather than full encoding space.
