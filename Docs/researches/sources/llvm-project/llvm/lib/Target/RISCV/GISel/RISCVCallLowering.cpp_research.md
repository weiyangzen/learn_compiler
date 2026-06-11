# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVCallLowering.cpp

Source group: `group-006559-b66424a27b05`
Grouped report: `Docs/researches/groups/group-006559-b66424a27b05_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVCallLowering.cpp`
- Purpose: GlobalISel call-lowering implementation for RISC-V. It lowers formal args, calls, returns, and varargs handling into generic MIR plus target pseudos/physreg assignments.
- Core handlers:
  - `RISCVOutgoingValueHandler` writes outgoing args/returns to registers or stack, extending/truncating as required and caching an SP virtual register for stack-address formation.
  - `RISCVIncomingValueHandler` reads incoming args/returns from physregs or fixed stack objects and defines the `markPhysRegUsed` hook.
  - `RISCVFormalArgHandler` marks formal-arg physregs as live-ins.
  - `RISCVCallReturnHandler` marks call return physregs as implicit defs on the call instruction.
- Important behavior:
  - Custom assignment logic handles special calling-convention cases:
    - `f32` in `i64` locs and `f16` in integer locs use extension/truncation shims.
    - split `f64` on RV32 is unmerged/merged across two `i32` locations, with mixed reg/stack handling.
  - `isSupportedArgumentType` / `isSupportedReturnType` gate current GISel coverage. Integers, pointers, FP scalars, arrays, structs of supported returns, and some scalable RVV vectors are allowed; byval args and fixed vectors are not.
  - `lowerReturn` builds `PseudoRET`, splitting values via `splitToValueTypes`, running `RetCC_RISCV`, and tagging `RISCVMachineFunctionInfo::setIsVectorCall()` when scalable-vector CC locations appear.
  - `lowerFormalArguments` similarly splits args, optionally injects hidden sret input, assigns locations via `CC_RISCV`, and preserves vararg register state.
  - `lowerCall` emits `ADJCALLSTACKDOWN`, target `PseudoCALL`/`PseudoCALLIndirect`, preserved-reg mask, outgoing assignments, `ADJCALLSTACKUP`, return-value handling, and regclass constraining for indirect callees.
- Varargs handling:
  - `saveVarArgRegisters` copies remaining integer arg registers into a fixed stack save area and records its frame index/save size in `RISCVMachineFunctionInfo`.
  - Alignment logic adds an extra slot when an odd number of arg registers are saved to preserve 2*XLEN alignment expectations.
- Dependencies:
  - Relies on calling-convention helpers (`CC_RISCV`, `RetCC_RISCV`), `RISCVSubtarget`, `RISCVMachineFunctionInfo`, generic `CallLowering` utilities, and MachineIRBuilder memory ops.
- Integration role:
  - This is the GlobalISel ABI bridge from LLVM IR types to target calling convention locations; it complements SelectionDAG lowering but is specific to GISel pipelines.
- Risks:
  - Support matrix is intentionally incomplete; unsupported types quietly return `false`, pushing responsibility to fallback paths.
  - Custom handling for split FP and RVV calls is narrow and ABI-sensitive.
  - Stack-address generation/alignment assumptions are duplicated here rather than sourced from a single frame-lowering API.
- Study notes:
  - Follow three flows separately: `lowerFormalArguments`, `lowerCall`, `lowerReturn`.
  - The custom `assignCustomValue` branches are the most ABI-specific and most likely to break when CC rules evolve.
