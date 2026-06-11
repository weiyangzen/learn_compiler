# Research: sources/llvm-project/llvm/test/tools/obj2yaml/ELF/mips-abi-flags.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/ELF/mips-abi-flags.yaml`
Purpose: validates structured decoding of `SHT_MIPS_ABIFLAGS`, machine-sensitive interpretation of raw type `0x7000002a`, and `EntSize` policy. Important fields are `ISA`, `ISARevision`, `ISAExtension`, `ASEs`, `FpABI`, register sizes, and `Flags1`; risk is special-section decoding on the wrong machine or default-entry-size confusion.
