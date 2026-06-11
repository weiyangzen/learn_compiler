# Research: sources/llvm-project/llvm/test/MC/Mips/macro-dla-32bit.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-dla-32bit.s`
- Purpose/config/deps/integration: Tests `dla` constant/address loading while assembling 32-bit triples, even with `.set mips64r2` inside the source. It covers immediate-only forms, base-register forms, non-PIC symbol lowering with `HI16/LO16` fixups, dest==base scratch handling through `$1`, and instruction choices among `addiu`, `ori`, `lui`, `addu`.
- Risks/study notes: The mixed 32-bit target plus 64-bit ISA setting is subtle and easy to misinterpret. This file is most useful for separating 32-bit `dla` behavior from the much larger 64-bit `macro-dla.s`.
