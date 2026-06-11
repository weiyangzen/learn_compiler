# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/dwarf-cfi.s

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/ARM/dwarf-cfi.s`
- Purpose/integration: minimal ARM DWARF unwind decode test analogous to the AArch64 one, assembled for `arm-linux`.
- Key/risk/study: the expected architecture-specific differences are `return_address_register: 14` and CFA `reg13 +0`, with a single `bx lr`; this is a baseline for ARM register numbering in DWARF output.
