# Research: sources/llvm-project/llvm/test/MC/Mips/macro-la.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-la.s`
- Purpose: non-PIC `la` macro coverage for 32-bit and N32 targets, for constants, base+offset forms, and symbolic addresses.
- Key config: O32 and N32 check prefixes; comment notes N64 is not yet handled via `dla`.
- Important symbols: `addiu`, `lui`, `ori`, `addu`, `%hi/%lo`, local label `1f`, scratch `$1` when destination is reused as base.
- Integration role: establishes the baseline absolute-address lowering rules that PIC and 64-bit variants build on.
- Risks/study notes: immediate range boundaries (`0x7fff/0x8000`, negative 16-bit cases) are heavily exercised because they drive `addiu` vs `ori/lui` selection.
