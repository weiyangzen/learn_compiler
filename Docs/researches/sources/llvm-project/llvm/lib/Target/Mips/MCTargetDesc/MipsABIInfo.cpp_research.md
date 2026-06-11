# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIInfo.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsABIInfo.cpp`
- Implements ABI selection and ABI-dependent register/opcode queries used across MC and codegen layers.
- Exposes two hidden command-line flags at file scope: `mips-jalr-reloc` and `mno-check-zero-division`. Their placement makes them visible to both asm parser and codegen libraries.
- `computeTargetABI()` resolves explicit `ABIName`, triple ABI hints, and pointer width defaults into `O32`, `N32`, or `N64`.
- Other helpers select argument registers, callee-allocated arg area size, stack/frame/global/null pointer registers, pointer-sized arithmetic opcodes, zero register, and EH data registers.
- Integration role: centralizes ABI policy so printer/emitter/backend code does not duplicate O32/N32/N64 conditionals.
- Risk: `computeTargetABI()` asserts on unknown non-empty ABI strings; bad option plumbing fails hard instead of degrading.
- Study note: `ArePtrs64bit()` and `AreGprs64bit()` are intentionally different; N32 has 32-bit pointers but 64-bit GPRs.
