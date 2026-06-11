# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-pclmul.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-pclmul.s`
- Purpose: verifies `pclmulqdq` register and memory-source forms.
- Important symbols/configuration: register form is 1 uOp, latency 5, throughput 1.00 on `BWPort0`; memory form adds a second uOp and load-port pressure.
- Dependencies/integration: depends on Broadwell carry-less multiply scheduling and correct immediate syntax printing.
- Risks: crypto-related instructions like `pclmulqdq` are often tuned separately from normal integer/vector multiplies; latency/throughput changes are high-signal regressions.
- Study notes: small but clear reference for single-port execution plus standard load-form expansion.
