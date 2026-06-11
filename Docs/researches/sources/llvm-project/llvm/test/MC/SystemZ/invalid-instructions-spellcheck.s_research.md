# Research: sources/llvm-project/llvm/test/MC/SystemZ/invalid-instructions-spellcheck.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/SystemZ/invalid-instructions-spellcheck.s`
Exercises SystemZ mnemonic spell-check diagnostics in `llvm-mc`, covering omitted mnemonics, over-distant garbage tokens, single-edit suggestions (`cpdtX`), broader edit-distance suggestion sets, and CPU-feature filtering (`z13` vs `zEC12`). Dependencies are `llvm-mc`, `FileCheck`, and target feature tables; integration role is guarding assembler UX and ensuring unsupported vector mnemonics are not suggested on pre-vector CPUs. Risk/study note: suggestion lists are intentionally heuristic and brittle to mnemonic-table changes, so this is a golden diagnostic test more than a semantic ISA test.
