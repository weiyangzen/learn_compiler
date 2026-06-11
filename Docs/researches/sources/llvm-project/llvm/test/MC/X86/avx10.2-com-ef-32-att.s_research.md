# Research: sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-32-att.s

Source group: `group-006969-6075bf2d5a61`
Grouped report: `Docs/researches/groups/group-006969-6075bf2d5a61_research.md`

## `sources/llvm-project/llvm/test/MC/X86/avx10.2-com-ef-32-att.s`
- Purpose: 32-bit AT&T-syntax encoding checks for AVX10.2 enhanced compare instructions `vcomx*` and `vucomx*`.
- Important configuration: `llvm-mc -triple i386 --show-encoding`; unlike Intel-syntax files, operand order is source-first AT&T style and memory operands use `disp(base,index,scale)`.
- Important symbols: `vcomxsd`, `vcomxsh`, `vcomxss`, plus unordered variants `vucomxsd`, `vucomxsh`, `vucomxss`; `{sae}` forms are checked for register-register compares.
- Coverage pattern: register form plus multiple memory forms for each element size, with large positive displacement, indexed addressing, base-only, scaled-index-only, and signed boundary displacements.
- Dependencies/integration role: validates the AT&T parser, operand-size selection (`sd/sh/ss`), SAE encoding bit, and EVEX bytes for i386 mode.
- Risks/study notes: only accepted encodings are tested; there are no negative tests for unsupported masking/broadcast on these scalar compare forms. The displacement choices are useful to study how LLVM emits short vs full displacements in 32-bit EVEX encodings.
