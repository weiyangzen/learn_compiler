# Research: sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/note-gnu-property.yaml

Source group: `group-007188-5a70826af152`
Grouped report: `Docs/researches/groups/group-007188-5a70826af152_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-readobj/ELF/RISCV/note-gnu-property.yaml`
- Purpose/integration: YAML-generated ELF32/ELF64 note test for RISC-V GNU property decoding, shared between readelf and readobj.
- Key/risk/study: the note uses owner `GNU`, type `5`, and desc bytes `000000c0 04000000 07...`, which should render as `RISC-V feature: ZICFILP-unlabeled, ZICFISS, ZICFILP-func-sig`; the only 32/64-bit difference visible here is padding.
