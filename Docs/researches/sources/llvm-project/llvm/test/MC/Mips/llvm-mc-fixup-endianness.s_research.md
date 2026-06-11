# Research: sources/llvm-project/llvm/test/MC/Mips/llvm-mc-fixup-endianness.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/llvm-mc-fixup-endianness.s`
- Purpose/config/deps/integration: Minimal encoding test that `llvm-mc -show-encoding` places branch fixup bytes in the correct positions for big-endian `mips` and little-endian `mipsel`. The only source instruction is `b foo`, with `A` placeholders marking relocatable bytes.
- Risks/study notes: Coverage is intentionally tiny, so it only guards byte ordering for one PC-relative branch shape. Useful as a sanity check for fixup endianness, not as a broad relocation test.
