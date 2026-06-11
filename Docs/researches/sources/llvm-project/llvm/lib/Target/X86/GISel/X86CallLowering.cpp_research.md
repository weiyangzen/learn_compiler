# Research: sources/llvm-project/llvm/lib/Target/X86/GISel/X86CallLowering.cpp

Source group: `group-006610-055497c4d081`
Grouped report: `Docs/researches/groups/group-006610-055497c4d081_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/GISel/X86CallLowering.cpp`
Purpose: GlobalISel call ABI lowering for x86. It lowers formal arguments, call sites, and returns into target-specific machine instructions and physical register/stack assignments.

Important symbols and behavior:
- `X86OutgoingValueAssigner` wraps `CCAssignFn` and tracks final stack size plus SysV vararg XMM usage.
- `X86OutgoingValueHandler` and `X86IncomingValueHandler` implement register/stack marshaling with `MachineIRBuilder`.
- `lowerReturn` handles normal returns, demoted sret returns, and explicit sret return registers via `X86MachineFunctionInfo`.
- `lowerFormalArguments` splits IR arguments to value types, rejects several unsupported ABI cases, and marks physical inputs as live-ins.
- `lowerCall` builds `CALL*` plus call frame setup/destroy, marshals args with `CC_X86`, adds call-preserved reg masks, and sets `%al` for SysV varargs on x86-64.

Dependencies:
- Uses generic call lowering infrastructure: `CallLowering`, `CCState`, `determineAndHandleAssignments`, `splitToValueTypes`.
- Depends on x86 ABI helpers and target state: `X86CallingConv.h`, `X86MachineFunctionInfo`, `X86Subtarget`, `X86RegisterInfo`, `TargetInstrInfo`.

Integration role:
- This is the GlobalISel ABI bridge between generic call/return MIR and concrete x86 calling convention mechanics.

Risks and limitations visible here:
- Explicitly incomplete: variadic formal arguments are rejected; `byval`, `inreg`, `swiftself`, `swifterror`, and multi-register argument cases are mostly unsupported.
- `lowerCall` is currently limited to Linux plus `CallingConv::C` / `CallingConv::X86_64_SysV`.
- Return-value reconstruction after calls looks unfinished: `NewRegs` is allocated but never populated before the merge path.

Study notes:
- The main control structure is “split args/returns -> assign with CCState -> materialize with handler”.
- Compare this file with SelectionDAG x86 call lowering if you need full ABI coverage; this implementation is a partial GlobalISel subset.
