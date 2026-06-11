# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/riscv-vendor-reloc.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/riscv-vendor-reloc.s`
- Purpose/integration: relocation-name resolution test for RISC-V vendor relocations, ensuring `R_RISCV_VENDOR` pairs only affect the immediately following vendor-custom relocation at the same offset.
- Key/risk/study: it covers known vendors `QUALCOMM` and `ANDES`, unknown vendor fallback, one-shot consumption, offset mismatch, and an intervening non-custom relocation; this is a state-machine test for relocation pretty-printing rather than relocation semantics.
