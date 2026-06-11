# Research: sources/llvm-project/llvm/test/MC/X86/apx/xor-reloc.s

Source group: `group-006964-5334af708e6c`
Grouped report: `Docs/researches/groups/group-006964-5334af708e6c_research.md`

## `sources/llvm-project/llvm/test/MC/X86/apx/xor-reloc.s`
- Purpose: relocation test for APX `xor` symbolic immediates, including `{nf}` variants.
- Important symbols/config: checks relocation class selection for 8/16/32/32S immediates across reg and memory destinations and APX 3-operand forms.
- Dependencies/integration: object writer relocation behavior via `llvm-readobj -r`.
- Risks: same class-selection hazards as `sub-reloc.s`; `{nf}` must remain relocation-neutral.
- Study notes: this file completes the pattern across APX ALU ops in this subset: plain encoding tests, Intel/AT&T syntax parity, and relocation-specific object tests.
