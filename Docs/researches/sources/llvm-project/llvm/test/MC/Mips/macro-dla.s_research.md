# Research: sources/llvm-project/llvm/test/MC/Mips/macro-dla.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla.s`
- Purpose/config/deps/integration: Huge non-PIC 64-bit `dla` regression suite for `mips64r2` and `mips64r6`. It maps many 64-bit constant regions to exact instruction sequences, then tests base-register forms, symbol fixups through `%highest/%higher/%hi/%lo`, `.set noat` fallback behavior, and temp-register strategies when destination overlaps the base.
- Risks/study notes: This is intentionally brittle because it freezes the assembler’s constant-synthesis heuristics and scratch-register policy in detail. Study it next to `macro-dli.s`: `dla` adds address semantics, relocations, and base-register combination on top of the same core immediate-builder patterns.
