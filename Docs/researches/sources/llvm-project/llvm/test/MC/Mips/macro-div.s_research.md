# Research: sources/llvm-project/llvm/test/MC/Mips/macro-div.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-div.s`
- Purpose/config/deps/integration: Main signed 32-bit divide macro suite for `mips32r2`, again split by trap mode. It verifies register/register and register/immediate spellings, special rewrites for `0`, `1`, `-1`, constant materialization through `$1`, non-trap branch-to-`break` sequences, and quotient extraction via `mflo`.
- Risks/study notes: This file locks classic branch-delay-slot expansion details and `$tmpN` label generation. It is the 32-bit analogue of `macro-ddiv.s`, with `neg` rather than `dneg` and `div` rather than `ddiv`.
