# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-adx.s

Source group: `group-007144-2921b0f53192`
Grouped report: `Docs/researches/groups/group-007144-2921b0f53192_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SkylakeClient/resources-adx.s`
- Purpose: instruction-table coverage for ADX-family `adcx`/`adox` register and memory forms on Skylake.
- Important configuration: `llvm-mca -mcpu=skylake -instruction-tables`; no timeline, only per-instruction modeling tables.
- Important symbols/content: eight forms spanning 32/64-bit and reg/mem operands. Checks verify 1-uOp register forms, 2-uOp memory forms, 1-cycle vs 6-cycle latency, and uniform port usage on `SKLPort0` and `SKLPort6` with load ports added for memory forms.
- Dependencies/integration: depends on Skylake instruction scheduling/port model and mnemonic alias normalization (`adcx`/`adox` checked as `adcx{l,q}` and `adox{l,q}`).
- Risks: narrow but important for big-integer codegen/perf work; incorrect flag-carry instruction modeling would distort arithmetic-chain analysis. This file does not test dependency interactions between `CF` and `OF`, only standalone instruction tables.
- Study notes: the visible result is that `adcx` and `adox` are modeled identically here in cost/resource terms.
