# Research: sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCCallLowering.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/GISel/PPCCallLowering.cpp`
- Purpose: partial GlobalISel call-lowering implementation for PowerPC, currently covering returns and formal arguments more than outgoing calls.
- Important symbols: `OutgoingArgHandler`, `PPCCallLowering::lowerReturn`, `lowerFormalArguments`, `PPCIncomingValueHandler::assignValueToAddress`, and `getStackAddress`.
- Dependencies: GlobalISel `CallLowering`, PowerPC calling convention helpers (`RetCC_PPC`, `ccAssignFnForCall`), `MachineIRBuilder`, and frame-info/memoperand utilities.
- Integration: return values are assigned with `OutgoingValueAssigner`; incoming arguments use `IncomingValueAssigner` plus fixed-stack objects and loads when args arrive on the stack.
- Risks: outgoing stack passing is explicitly unimplemented (`assignValueToAddress` and `getStackAddress` `llvm_unreachable`), and `lowerCall` simply returns `false`, so call support is incomplete. `PPCIncomingValueHandler::StackUsed` is declared but not initialized here.
- Study notes: the code is clearly bootstrapping GlobalISel support around the simpler cases first; the actual lowering of call sites is the major missing piece.
