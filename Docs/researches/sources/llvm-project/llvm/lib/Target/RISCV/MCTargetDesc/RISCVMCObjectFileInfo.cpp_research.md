# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCObjectFileInfo.cpp

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMCObjectFileInfo.cpp`
Very small target-object-file policy file. It makes text-section alignment depend on `Zca` support: 2-byte alignment when compressed instructions are available, otherwise 4 bytes. Integration-wise this feeds object-section layout through `MCObjectFileInfo` and is queried by the asm printer/object streamer stack. Risk is low, but it encodes an ABI/tooling-visible assumption that minimum instruction alignment equals the smallest supported instruction width.
