# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9a-sysp.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9a-sysp.s`
- Purpose: baseline encoding test for the generic `sysp` instruction that operates on paired 64-bit registers as a 128-bit system register interface.
- Important symbols/configuration: exercises raw operand form `sysp #<op1>, <Cn>, <Cm>, #<op2>{, <Xt1>, <Xt2>}` against TTBR/PAR/VTTBR-like encodings; many register-pair combinations confirm low-bit encoding behavior and `x31/xzr` canonicalization.
- Dependencies: `llvm-mc`, `llvm-objdump`, round-trip disassembly via re-encoding.
- Integration role: serves as the low-level foundation behind named aliases like `tlbip`; it verifies generic encoding semantics independent of feature-specific spellings.
- Risks/study notes: the end of the file is especially important. `x30, x31` prints as `x30, xzr`, while `x31, x31` or omitted registers collapse to the registerless form, documenting canonical printer behavior for all-ones register fields.
