# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-cmov.s

Source group: `group-007122-a9ccea0bc6ed`
Grouped report: `Docs/researches/groups/group-007122-a9ccea0bc6ed_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/IceLakeServer/resources-cmov.s`
Purpose: exhaustive conditional-move scheduler regression for 16/32/64-bit forms and all condition codes. Important coverage: register and memory sources for every `cmovcc`; most reg forms are 1 uOp/1-cycle/0.50 throughput, but `cmova/cmovbe` variants are modeled heavier at 2 uOps/2 cycles/1.00 throughput, and memory forms add one extra load uOp. Dependencies/integration: exercises mnemonic aliases, operand-size suffixing, and fine-grained per-condition scheduling entries. Risks/study notes: the asymmetric cost for only some conditions is the key non-obvious behavior; if conditions are ever normalized in the backend, this file should expose it immediately.
