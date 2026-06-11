# Research: sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.cpp

Source group: `group-006614-2c7f0fdf8ad5`
Grouped report: `Docs/researches/groups/group-006614-2c7f0fdf8ad5_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86CallingConv.cpp`
- C++ support layer for X86 calling conventions that cannot be expressed cleanly in TableGen; it plugs custom allocation rules into the generated `CC_X86` and `RetCC_X86` entrypoints.
- Key helpers cover split `__mmask64` regcall on 32-bit (`CC_X86_32_RegCall_Assign2Regs`), vectorcall SSE/GPR assignment and HVA shadowing, MCU inreg packing, interrupt-ABI stack ordering, pointer widening on x86-64, and special i128/fp128 handling; all operate through `CCState`, `CCValAssign`, `ArgFlags`, and `X86Subtarget`.
- Risks and study notes: several paths are ABI-fragile and rely on front-end guarantees (`llvm_unreachable` on impossible vectorcall states, `AnyReg` intentionally unsupported outside stackmap/patchpoint); reading this file is easiest alongside the delegation tree in `X86CallingConv.td`.
