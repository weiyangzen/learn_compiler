# Research: sources/llvm-project/llvm/test/MC/Sparc/sparcv9-synthetic-instructions.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv9-synthetic-instructions.s`
- Purpose: tests SPARCv9 synthetic-instruction lowering, especially `setx`, `setuw`, and `setsw`, and confirms those synthetics are unavailable in v8 mode.
- Important symbols/configuration: dual `V8`/`V9` RUN lines; constants cover tiny immediates, full 32-bit values, full 64-bit values, arithmetic expressions, and relocatable expressions like `(.BB1-.BB0)` and `.`; output checks verify multi-instruction expansions using `sethi`, `or`, `sllx`, and `sra`.
- Dependencies: assembler synthetic expander, constant-range analysis, relocation expression handling (`%hi/%lo/%hh/%hm`), and v9 feature gating.
- Integration role: validates frontend macro expansion rules that hand-written assembly may depend on, especially 64-bit constant materialization.
- Risks: expansion policy is printer-sensitive and can change if the backend chooses shorter encodings; no object-level relocation checks here, only textual expansion.
- Study notes: this file is the clearest view of LLVM’s heuristic ladder for constant materialization: small signed immediates collapse to `mov`, 32-bit values use `sethi/or`, and true 64-bit values use split high/high-mid plus `sllx`.
