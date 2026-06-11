# Research: sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCTargetDesc.cpp

Source group: `group-006528-0de8d2524187`
Grouped report: `Docs/researches/groups/group-006528-0de8d2524187_research.md`

## `sources/llvm-project/llvm/lib/Target/MSP430/MCTargetDesc/MSP430MCTargetDesc.cpp`
This wires up all MC-side factories: asm info, instr/register/subtarget info, inst printer, code emitter, asm backend, and object streamer. It also seeds initial DWARF CFI state for CFA and return address using hardcoded 2-byte stack growth, so study this alongside frame lowering if unwind/debug behavior needs validation.
