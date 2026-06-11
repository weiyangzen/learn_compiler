# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-adx.s

Source group: `group-007165-ae88be2d940b`
Grouped report: `Docs/researches/groups/group-007165-ae88be2d940b_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver3/resources-adx.s`
- Purpose: instruction-table test for Znver3 scheduling/resource modeling of ADX instructions `adcx` and `adox`, in 32/64-bit register and memory-source forms.
- Important configuration: `RUN` uses `llvm-mca ... -instruction-tables`; no timelines, only per-instruction latency/throughput/resource tables.
- Key expectations: all forms are `1` uOp; register forms have latency `1`, throughput `1.00`; memory forms have latency `5`, `MayLoad`, and add evenly distributed AGU/LSU/load pressure (`0.33` each across the three-way load path) while all forms consume all four ALUs.
- Integration role: checks the Znver3 machine model’s decomposition of ADX ops into integer execution plus optional load resources.
- Risks/study notes: this does not validate CF-vs-OF dependency behavior, only standalone instruction costs; any rebalance of symmetric ALU or load-port accounting will require bulk check regeneration.
