# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCV.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCV.h`
Top-level backend interface header for the non-MC RISC-V target. It includes `RISCVBaseInfo.h` and declares the pass factory functions, pass initializers, instruction selector creation, and the new-pass-manager `RISCVCodeGenPreparePass`. Integration role is linker-like: it is the common declaration surface used by pass registration and target-machine code. Risk is low here; the main point is discovering the backend pipeline surface area and which transforms are RISC-V-specific.
