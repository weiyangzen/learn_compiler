# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.h

Source group: `group-006591-55e6b15a8ca9`
Grouped report: `Docs/researches/groups/group-006591-55e6b15a8ca9_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZISelLowering.h`
Purpose: declares `SystemZTargetLowering`, the central SelectionDAG lowering interface for the SystemZ backend. It defines target-specific legalization, call/return lowering, inline asm handling, atomic lowering, custom inserters, DAG combines, and ABI-sensitive register/value splitting.

Important symbols/configuration: `SystemZICMP::{Any, UnsignedOnly, SignedOnly}` classifies integer compare flavor requirements. `SystemZTargetLowering` overrides a wide surface of `TargetLowering`, including vector legalization (`getPreferredVectorAction` widens most subvectors, but scalarizes/splits `f16` vectors), calling-convention breakdown, immediate legality, addressing-mode checks, tail-call decisions, known-bits/sign-bit reasoning, atomic extension modes, Swift error support, and stack probing. The private section is organized as lowering helpers (`lower*`), combine helpers (`combine*`), and custom MI emitters (`emit*`). `SystemZVectorConstantInfo` analyzes 128-bit vector constants for legal encodings.

Dependencies: directly depends on `SystemZ.h`, `SystemZInstrInfo.h`, `MachineBasicBlock`, `SelectionDAG`, `TargetLowering`, and standard `std::optional`. The API shape shows integration with LLVM DAG types (`SDValue`, `EVT`, `MVT`, `ISD`), machine IR (`MachineInstr`, `MachineFunction`), and ABI/calling-convention infrastructure.

Integration role: this header is the contract between generic LLVM legalization/isel and SystemZ-specific lowering logic implemented elsewhere. It sits at the boundary where IR operations become SystemZ DAG nodes, libcalls, custom pseudos, or post-isel machine basic block expansions. Inline asm constraint handling and EH/stack guard hooks also make it backend ABI glue.

Risks: this file is declaration-heavy, so behavior must be verified in the `.cpp`; several methods are explicitly ABI- or feature-sensitive (`LowerFormalArguments`, `LowerCall`, `LowerReturn`, vector calling-convention helpers, tail-call logic, `getRegisterByName`). The mutable `IsInternalCache` introduces statefulness inside an otherwise query-like interface. FP/vector/f128 handling clearly branches on subtarget features, so small rule changes can ripple into calling convention and legalization behavior.

Study notes: start with `LowerOperation`, `EmitInstrWithCustomInserter`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, and `PerformDAGCombine`, then map private `lower*` and `emit*` helpers back to the public overrides. `SystemZVectorConstantInfo` is worth following separately because it encodes backend-specific constant materialization constraints.
