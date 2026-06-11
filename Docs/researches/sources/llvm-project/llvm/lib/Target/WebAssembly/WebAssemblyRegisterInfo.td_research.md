# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.td

Source group: `group-006607-b98488ad152d`
Grouped report: `Docs/researches/groups/group-006607-b98488ad152d_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyRegisterInfo.td`
- Purpose: TableGen source defining nominal physical registers and register classes for the WebAssembly backend.
- Important symbols/config: special regs `FP32/FP64/SP32/SP64`, pseudo regs `VALUE_STACK` and `ARGUMENTS`, nominal typed regs like `I32_0`, and classes `I32`, `I64`, `F32`, `F64`, `V128`, `FUNCREF`, `EXTERNREF`, `EXNREF`.
- Dependencies/integration: feeds generated register-info code, interacts with stackification (`VALUE_STACK`) and live-in argument ordering (`ARGUMENTS`).
- Risks/study notes: despite WebAssembly lacking a real hardware register file, LLVM still needs physical-register-like descriptors. The pseudo regs are semantic ordering devices, not machine resources.
