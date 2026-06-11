# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmov.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/pmov.s`
Purpose: positive encoding/disassembly coverage for `pmov` in both directions and all widths. Symbols/config: feature gate `+sme2p1` or `+sve2p1`; tests explicit and omitted `[0]` aliases, bare `zN`/`pN.b` shorthands, and multiple lane values for `.h/.s/.d`. Deps/integration: good end-to-end MC regression for aliases plus canonical disassembly normalization. Risks/study: canonical output often inserts `[0]` or drops it depending on width, so this is an aliasing reference file.
