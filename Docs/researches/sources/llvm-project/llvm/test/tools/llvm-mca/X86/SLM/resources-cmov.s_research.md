# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-cmov.s

Source group: `group-007130-ebd0ba8761c6`
Grouped report: `Docs/researches/groups/group-007130-ebd0ba8761c6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SLM/resources-cmov.s`
- Purpose: exhaustive SLM regression for conditional moves across 16/32/64-bit widths and all standard condition codes.
- Important configuration: `RUN` uses `-mcpu=slm`; every condition is tested in register and memory-source form.
- Important symbols/data: all register forms are uniformly `1` uOp, latency `2`, throughput `1.00`; all memory forms stay `1` uOp but latency rises to `5` and add `MayLoad`. Resource checks consistently consume `SLM_IEC_RSV0/1`, with memory forms additionally using `SLM_MEC_RSV`.
- Dependencies: `llvm-mca`’s SLM integer execution and load-port model; X86 operand-size/cmov mnemonic aliases.
- Integration role: broad sanity check that condition code variants do not accidentally diverge in the model and that width changes do not alter scheduling on this core.
- Risks/study notes: because the file is intentionally repetitive, failures usually indicate a table-generation or itinerary-class mismatch rather than an isolated single opcode bug.
