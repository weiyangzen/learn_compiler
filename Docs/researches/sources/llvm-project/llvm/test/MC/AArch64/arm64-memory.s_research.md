# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-memory.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-memory.s`
- Purpose: exhaustive MC encoding regression for AArch64 scalar/vector memory forms on Darwin, covering indexed, unscaled, unprivileged, pre/post-indexed, register-offset, literal, exclusive/acquire-release, pair loads/stores, and assembler aliasing to `ldur/stur`.
- Important symbols/config: `foo:` is the only local label used both as a literal target and as a base for relocation-style pageoff operands like `_foo@PAGEOFF`; the test runs with `llvm-mc -triple arm64-apple-darwin -show-encoding` and validates exact encodings with `FileCheck`.
- Dependencies: assembler parser/encoder, Darwin-specific modifier parsing (`@PAGEOFF`), system register naming for prefetch operands, and FileCheck bit-pattern matching (`0bAAAA...`) for relocatable fields.
- Integration role: broad regression net for the AArch64 MC layer, especially operand parsing and instruction selection between scaled `ldr/str` and unscaled `ldur/stur` aliases for negative or unaligned immediates.
- Risks: very brittle to pretty-printing or mnemonic canonicalization changes; alias tests can fail if assembler preference rules shift; pageoff checks only validate encoding shape, not relocation objects.
- Study notes: the final alias block is the key semantic part: plain `ldr/str` syntax is expected to lower to unscaled encodings when the offset is negative or misaligned.
