# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-adx.s

Source group: `group-007134-a44081bea728`
Grouped report: `Docs/researches/groups/group-007134-a44081bea728_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-adx.s`
- Purpose: validates Sapphire Rapids scheduling/resource data for ADX carry-chain instructions `adcx` and `adox` in 32-bit, 64-bit, and memory-source forms.
- Important configuration: `llvm-mca -instruction-tables` with `-mcpu=sapphirerapids`; checks cover uOps, latency, throughput, load flags, and per-port pressure.
- Important symbols/data: register-register forms are `1` uOp, `1` cycle, `0.50` throughput; memory forms are `2` uOps, `6` cycles, `0.50` throughput. Resource pressure concentrates on `SPRPort00` and `SPRPort06`, with memory forms additionally consuming load ports (`SPRPort02/03`) and `SPRPort10`.
- Dependencies/integration: depends on X86 ADX instruction definitions in the assembler and the Sapphire Rapids scheduler model exposed through `llvm-mca`.
- Risks: ADX instructions are often tuned carefully for big-integer codegen, so backend scheduling changes here can affect performance-sensitive consumers and will immediately surface in this focused regression.
- Study notes: the file is intentionally minimal and symmetric, making it a good reference for how LLVM differentiates register and memory ADX forms without conflating `adcx` and `adox`.
