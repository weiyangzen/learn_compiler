# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-adx.s

Source group: `group-007103-25230170eb34`
Grouped report: `Docs/researches/groups/group-007103-25230170eb34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Generic/resources-adx.s`
- Purpose: validates instruction-table modeling for ADX carry-chain instructions `adcx` and `adox` in 32-bit and 64-bit, register and memory forms.
- Important configuration: generic `x86-64`, `-instruction-tables`, eight total instructions.
- Key symbols/data: register forms are `2` uOps with latency `2`, throughput `0.67`; memory forms are `3` uOps with latency `7`. Resource usage is spread across `SBPort0`, `SBPort1`, `SBPort5`, plus load ports for memory operands.
- Dependencies/integration: guards the arithmetic/resource model for ADX separately from legacy `adc`; useful for tools that reason about multi-precision add chains.
- Risks/study notes: the equal treatment of `adcx` and `adox` is intentional here; if future modeling differentiates flag-domain behavior, this file would need coordinated updates.
