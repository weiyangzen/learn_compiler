# Research: sources/llvm-project/llvm/lib/Target/Mips/MipsCallLowering.cpp

Source group: `group-006533-91ba00865889`
Grouped report: `Docs/researches/groups/group-006533-91ba00865889_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MipsCallLowering.cpp`
- Purpose: GlobalISel call/return/formal-argument lowering for MIPS, covering register/stack assignments, varargs setup, PIC calls, and a custom split-f64-in-GPRs case.
- Important symbols:
  - `MipsIncomingValueHandler` / `MipsOutgoingValueHandler`: override `CallLowering` hooks for copying assigned values to/from physregs or stack locations.
  - `assignCustomValue(...)`: special-case lowering for `f64` split across two `i32` GPR locations; handles endian swap and merge/unmerge.
  - `lowerReturn()`: builds `Mips::RetRA`, computes return assignments via `MipsCCState` + `CCAssignFnForReturn`.
  - `lowerFormalArguments()`: lowers incoming args, reserves ABI callee-allocated arg area, and materializes fixed objects for vararg register spill slots.
  - `lowerCall()`: lowers outgoing args, emits `ADJCALLSTACKDOWN/UP`, picks `JAL` vs `JALRPseudo`, handles PIC global callees and implicit `GP` management, then lowers return values from call defs.
  - Type filters: `isSupportedArgumentType()` and `isSupportedReturnType()`.
- Dependencies:
  - `MipsTargetLowering` for assignment functions.
  - `MipsTargetMachine` / `MipsABIInfo` / `MipsFunctionInfo` for ABI stack reservation and PIC global base register handling.
  - Generic GlobalISel infrastructure: `MachineIRBuilder`, `CallLowering`, `CCValAssign`, `MachineMemOperand`, `MachineFrameInfo`.
- Integration role: this is the GlobalISel-side ABI lowering layer, parallel to SelectionDAG lowering, translating LLVM IR call semantics into MIPS machine IR plus calling-convention bookkeeping.
- Risks:
  - Hard-coded pointer type width is `LLT::pointer(0, 32)` in multiple places; this is visible backend policy in this file and worth checking against wider-address configurations elsewhere.
  - `lowerCall()` currently supports only `CallingConv::C`; many cases return `false` early (`byval`, unsupported types, some `sret` misuse).
  - Special-calling-convention support is incomplete here; the file explicitly notes it “should use `MipsCCState::getSpecialCallingConvForCallee`” but cannot yet.
- Study notes:
  - Follow the dataflow: `splitToValueTypes` -> `determineAssignments` -> `handleAssignments`.
  - Compare incoming vs outgoing handlers; they encode most of the backend-specific ABI behavior.
