# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-adx.s

Source group: `group-007155-f3eb58be88e6`
Grouped report: `Docs/researches/groups/group-007155-f3eb58be88e6_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver1/resources-adx.s`
- Purpose: instruction-table test for Zen 1 ADX instructions `ADCX` and `ADOX`, both register and memory forms.
- Configuration: `-instruction-tables`.
- Important symbols:
  - `adcx{l,q}` and `adox{l,q}`
  - memory forms `(%rbx), %ecx/%rcx`
- Important checks:
  - Register forms: `1` uOp, latency `1`, throughput `0.25`.
  - Memory forms: `2` uOps, latency `5`, throughput `0.50`, `MayLoad=*`.
  - Resource pressure is symmetric across `ZnAGU0/1` and `ZnALU0..3`, with memory forms adding AGU usage.
- Integration role: validates per-instruction scheduling tables for the ADX feature set, independent of dependency/timeline behavior.
- Risks: table-only tests are broad but shallow; they will not catch flag-dependence nuances beyond uOp/latency/ports.
- Study notes: useful lookup file for Zen 1 ADX costs.
