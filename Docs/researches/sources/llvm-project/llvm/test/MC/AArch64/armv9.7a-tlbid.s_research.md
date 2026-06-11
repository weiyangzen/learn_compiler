# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-tlbid.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-tlbid.s`
- Purpose: positive/feature-gated test for Armv9.7-A TLBI domain forms where some legacy no-register TLBI ops gain valid register-operand encodings under `+tlbid`.
- Important symbols/configuration: enabled with `-mattr=+tlbid,+tlb-rmi,+tlbiw`; compares bare forms, `xzr`/`x31` normalization, and real register operands for `vmalle1*`, `alle*`, `vmalls12e1*`, `vmallws2e1*`.
- Dependencies: assembly with and without `+tlbid`, disassembly with and without the feature, and round-trip checks. `CHECK-UNKNOWN` frequently expects raw `sys` decoding when the feature is disabled.
- Integration role: verifies the nontrivial rule that the same mnemonic may canonicalize to a no-register form for `xzr/x31` but to a feature-specific two-operand form for general registers.
- Risks/study notes: this file is about aliasing policy as much as encoding. The `xzr`/`x31` cases are key: they prove the parser/pretty-printer collapses register-operand encodings back to legacy mnemonic spelling when the encoded register is all-ones.
