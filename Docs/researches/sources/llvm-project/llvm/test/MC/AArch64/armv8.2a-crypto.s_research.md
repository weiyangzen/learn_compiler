# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto.s

Source group: `group-006746-de7146fca297`
Grouped report: `Docs/researches/groups/group-006746-de7146fca297_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.2a-crypto.s`
- Purpose: feature-gating and encoding coverage for SHA3 and SM3/SM4 instructions in generic AArch64 syntax.
- Important symbols/configuration: separate runs with `+sha3,-sm4`, `+sm4,-sha3`, no features, and `+v8r`; `CHECK-SHA` covers SHA3-family encodings, `CHECK-SM` covers SM3/SM4-family encodings.
- Dependencies: independent feature flags `sha3` and `sm4`; parser/printer for vector typed operands.
- Integration role: proves the assembler does not over-enable instructions when only one crypto subset is present.
- Risks: mixed file means failures can come from either feature bundle; note `sm3*` is validated under `CHECK-SM`, so LLVM is treating that group under `sm4` gating in this test surface.
- Study notes: this is primarily a capability matrix test, not a negative operand-shape test.
