# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/adcx-adox-read-advance.s

Source group: `group-007112-e31957bf56f0`
Grouped report: `Docs/researches/groups/group-007112-e31957bf56f0_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Haswell/adcx-adox-read-advance.s`
- Purpose: Haswell regression for missing read-advance on implicit `EFLAGS` reads in `adcx` and `adox` (`PR51494` noted in comments).
- Important configuration: `-mcpu=haswell -timeline -iterations=2`; two separate `LLVM-MCA-BEGIN/END` regions isolate `adcx` and `adox`.
- Important symbols/patterns: single instruction per region, `adcx (%rdi), %rcx` and `adox (%rdi), %rcx`; checks cover identical uOps/latency/resource use and timeline shape.
- Dependencies/integration: specifically exercises `llvm-mca`’s dependency/read-advance logic for implicit flag operands in the Haswell scheduling model.
- Risks: implicit operand handling is easy to miss because syntax does not show the dependency; a regression would change the timeline wait/execute staging without changing assembly parsing.
- Study notes: both regions intentionally match, showing that carry-chain and overflow-chain variants should behave the same from the model’s perspective here.
