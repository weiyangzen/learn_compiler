# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-arm64-fixup.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-arm64-fixup.s`
- Purpose: verifies emitted fixup kinds for PC-relative `adr`/`adrp` operands on Mach-O AArch64.
- Important symbols/configuration: `foo:`, local label `Lbar`, external-style `_printf@page`; `RUN` uses `llvm-mc --show-encoding`.
- Dependencies/integration role: checks that assembler emits `fixup_aarch64_pcrel_adr_imm21` for `adr` and `fixup_aarch64_pcrel_adrp_imm21` for `adrp`, which feeds relocation lowering later.
- Risks: tiny file covers only two fixup classes and only Mach-O page syntax; does not validate final relocation records.
- Study notes: useful minimal reference for separating same-page `adr` from page-based `adrp` fixup generation.
