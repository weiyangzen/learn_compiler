# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-tls-modifiers-darwin.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-tls-modifiers-darwin.s`
- Purpose: verifies Darwin TLS page/pageoff modifier parsing and pretty-printing for TLV references.
- Important symbols/config: uses `_var@TLVPPAGE` and `_var@TLVPPAGEOFF` with `adrp`, `ldr`, and `add`; target is `arm64-apple-ios7.0`.
- Dependencies: Darwin-specific TLS relocation modifier parsing and instruction printers.
- Integration role: protects Apple TLS syntax acceptance in the assembler frontend.
- Risks: checks are printer-oriented and do not inspect emitted relocations/object data.
- Study notes: the `adrp` check intentionally matches truncated printed spelling `_var@TLVPPAG`, reflecting current canonical output behavior.
