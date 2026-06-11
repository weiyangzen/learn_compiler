# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto-apple.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto-apple.s`
- Purpose: Apple syntax/variant coverage for Armv8.2 crypto/SHA3/SM4 instructions under `-output-asm-variant=1`.
- Important symbols/configuration: tests Apple-flavored formatting like `sha512h.2d q0, q1, v2` and exact encodings for SHA3 (`eor3`, `xar`, `bcax`, `rax1`) and SM3/SM4.
- Dependencies: `+sha3,+sm4`, Apple asm variant printer, parser support for `q` aliases mixed with `v`.
- Integration role: catches platform-specific assembly syntax regressions independent of encoding correctness.
- Risks: syntax is variant-specific, so generic AArch64 parser/printer refactors can break Apple formatting without changing opcodes.
- Study notes: useful contrast with the generic `armv8.2a-crypto.s`, which uses canonical `vN.<ty>` spellings.
