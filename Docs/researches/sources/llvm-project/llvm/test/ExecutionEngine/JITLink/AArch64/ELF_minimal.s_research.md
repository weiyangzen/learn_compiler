# Research: sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_minimal.s

Source group: `group-006709-0d2cc331ab28`
Grouped report: `Docs/researches/groups/group-006709-0d2cc331ab28_research.md`

## `sources/llvm-project/llvm/test/ExecutionEngine/JITLink/AArch64/ELF_minimal.s`
Purpose: smoke test that a minimal PIC AArch64 ELF object links under JITLink. The code is simple `sub1` plus `main` calling it, so the integration value is end-to-end object ingestion rather than edge-case relocation coverage.
