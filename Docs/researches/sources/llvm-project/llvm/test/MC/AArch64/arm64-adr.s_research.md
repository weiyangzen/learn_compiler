# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-adr.s

Source group: `group-006743-e6e2b73be7e5`
Grouped report: `Docs/researches/groups/group-006743-e6e2b73be7e5_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-adr.s`
- Purpose: Darwin-style `arm64` syntax test for `adr`/`adrp`, including fixup generation and invalid offset diagnostics.
- Important symbols/configuration: immediate encodings for `#0` and `#1`, symbolic targets, and reserved-word-like labels (`lsl`, `ror`, `uxtb`) that must still parse as symbols in this context.
- Dependencies/integration: `llvm-mc -show-encoding` output plus separate stderr checks for out-of-range or non-encodable immediates.
- Risks/study notes: useful for understanding parser disambiguation and fixup kinds `fixup_aarch64_pcrel_adr_imm21` vs `fixup_aarch64_pcrel_adrp_imm21`.
