# Research: sources/llvm-project/llvm/test/MC/Sparc/sparcv9-instructions.s

Source group: `group-006944-ff5b79a3c318`
Grouped report: `Docs/researches/groups/group-006944-ff5b79a3c318_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/sparcv9-instructions.s`
- Purpose: broad compatibility test showing which mnemonics are rejected under SPARC v8 but accepted or feature-gated under SPARCv9, with exact printed canonical forms and encodings for accepted v9 instructions.
- Important symbols/configuration: dual RUN lines, `not llvm-mc ... -triple=sparc` with `V8` error checks and `llvm-mc ... -triple=sparcv9` with `V9` encoding checks; covers arithmetic aliases (`addc`→`addx`, `subc`→`subx`), wider loads/stores (`lduw`, `ldsw`, `ldx`, `ldq`), ASI-tagged accesses, privileged register ops `wrpr/rdpr`, `rd`/`wr` special registers, `prefetch/prefetcha`, and trap-control ops `done/retry/saved/restored`.
- Dependencies: SPARC feature gating, alias mapping, expression evaluation in immediates like `(130+1)`, ASI parsing, and error-message stability.
- Integration role: key cross-version contract test for the assembler frontend; it verifies both acceptance/rejection and canonical output spelling across many v9-only instruction families.
- Risks: error text and column positions are brittle; coverage is wide but mostly positive for v9, so malformed operand variants inside each family are not exercised here; alias canonicalization can change expected text frequently.
- Study notes: this file is best read as a v8/v9 delta map. The `V8` checks tell you which functionality is feature-gated versus completely unknown to v8 parsing.
