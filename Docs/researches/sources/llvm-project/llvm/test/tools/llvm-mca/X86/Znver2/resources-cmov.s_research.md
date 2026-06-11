# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-cmov.s

Source group: `group-007160-442d9c49c642`
Grouped report: `Docs/researches/groups/group-007160-442d9c49c642_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-cmov.s`
- Purpose: exhaustive conditional-move coverage for Znver2 across all condition codes and operand sizes `w/l/q`, with both register and memory sources.
- Important symbols/config: enumerates every `cmovcc` spelling explicitly; output checks normalize them into canonical mnemonics such as `cmovow`, `cmovbeq`, `cmovgl`.
- Dependencies/integration: verifies uniform scheduler behavior for the entire `cmov` family and confirms that memory-source forms add load/AGU cost while keeping the ALU-side profile constant.
- Notable visible behavior: register forms are all `1` uOp, latency `1`, throughput `0.25`; memory forms are all `2` uOps, latency `5`, throughput `0.33`.
- Risks/study notes: huge repetition makes it brittle but also good at catching accidental per-opcode table drift; it tests modeled timing, not flag dependency behavior in real execution.
