# Research: sources/llvm-project/llvm/test/Object/Inputs/macho-invalid-fat-arch-size.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/Object/Inputs/macho-invalid-fat-arch-size.yaml`
Purpose: minimal fat Mach-O fixture with one slice whose declared size is incompatible with the empty `Slices:` payload. Important fields are the fat header magic `0xCAFEBABE`, one `FatArch` entry, and `size: 32` at offset `0x20`. Study note: this is a negative input for size/bounds validation in fat-binary readers.
