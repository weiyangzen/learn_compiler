# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vbmi2.s

Source group: `group-007139-e8b4f24017e9`
Grouped report: `Docs/researches/groups/group-007139-e8b4f24017e9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-avx512vbmi2.s`
- Purpose: broad VBMI2 regression covering compress/expand plus immediate and variable doubleword/qword/word funnel-shift instructions on ZMM Sapphire Rapids.
- Important symbols/configuration: beyond normal register/load/store/mask/zeroing coverage, the `CHECK` tables expose `HasSideEffects (U)` on several `vpcompress*`/`vpexpand*` forms and heavy store-port usage for memory-destination compress instructions. Broadcast-memory forms are included for many shift families.
- Dependencies/integration: depends on `llvm-mca` correctly modeling both execution timing and special flags. This file spans several behavior classes: compress/expand with side-effect/store semantics, and many funnel shifts with lighter ALU-style costs.
- Risks: highest complexity in this group. The mix of register-only “side effect” flags, memory stores, broadcast loads, and masked variants makes it easy for scheduler or table-generation changes to drift. Because the check block is huge, localized regressions can be buried.
- Study notes: `vpcompressb/w` and `vpexpandb/w` are much more expensive than the shift families and dominate port 5 plus store resources; many shift ops are cheap 1-uop instructions, while mask forms of `vpshldd/q` and `vpshrdd/q` visibly add extra uops and some port-5 pressure.
