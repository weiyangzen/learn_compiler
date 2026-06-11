# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ELF_ppc64_ehframe.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/ppc64/ELF_ppc64_ehframe.s`
Purpose: debug-only `.eh_frame` splitting test for PPC64 big- and little-endian. `main` includes TOC setup, exception-throwing calls, and `.cfi_*` annotations; integration checks CIE/FDE processing and PC-begin edge handling in the trace. Study note: PPC64 tests also implicitly stress TOC-aware function prologues.
