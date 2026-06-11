# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-adx.s

Source group: `group-007159-a0ed379c11df`
Grouped report: `Docs/researches/groups/group-007159-a0ed379c11df_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-adx.s`
Instruction-table coverage for ADX carry-chain ops on Znver2: `adcx*` and `adox*`, both register and memory forms, in 32-bit and 64-bit variants. The important outputs are per-instruction uOps/latency/throughput and the resource split showing register forms as 1-uOp ALU ops while memory forms add AGU/load cost and 5-cycle latency. Integration role is table-driven verification of the backend scheduling model rather than dependency behavior; risk is duplication-heavy assertions that all must be updated consistently when the model changes.
