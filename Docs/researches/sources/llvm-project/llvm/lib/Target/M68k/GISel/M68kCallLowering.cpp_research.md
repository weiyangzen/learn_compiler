# Research: sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kCallLowering.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/GISel/M68kCallLowering.cpp`
- Purpose: GlobalISel lowering for M68k formal args, returns, and calls.
- Important symbols: `M68kCallLowering`, `M68kOutgoingArgHandler`, `M68kIncomingValueHandler`, `CallReturnHandler`, `lowerReturn`, `lowerFormalArguments`, `lowerCall`, `enableBigEndian`.
- Dependencies: target calling-convention assignment from `M68kTargetLowering`, `MachineIRBuilder`, frame info, register info, `TargetInstrInfo`.
- Integration role: converts IR call ABI decisions into generic machine IR copies, loads/stores, call sequence pseudos, and target call opcodes (`CALLq`, `CALLj`, `CALLb`).
- Risks/study notes: opcode choice depends on PIC and callee form; stack address generation is explicit. Comment in header says return support was limited, but this file already handles return values, so study both to judge current backend maturity.
