# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetMachine.h

Source group: `group-006576-f8f565473046`
Grouped report: `Docs/researches/groups/group-006576-f8f565473046_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVTargetMachine.h`
Purpose: declaration of the RISC-V target machine and its main extension points into LLVM’s codegen pipeline.

Important symbols/configuration: `RISCVTargetMachine` owns object-file lowering and a mutable map of cached `RISCVSubtarget`s. It overrides subtarget lookup, pass-config creation, machine-function-info YAML conversion/parsing, TTI, noop address-space-cast behavior, pass-builder callbacks, and both pre/post RA machine scheduler creation. It also declares `createRISCVVectorMaskDAGMutation`.

Dependencies: depends on `RISCVSubtarget`, MC target descriptors, `CodeGenTargetMachineImpl`, and MIR YAML interfaces.

Integration role: interface layer between generic LLVM target-machine APIs and the concrete RISC-V backend implementation in `.cpp`. The deleted zero-arg `getSubtargetImpl()` documents an important invariant: subtargets are function-specific, not global.

Risks: small file, but the mutable subtarget map and function-specific subtarget rule are critical assumptions for correctness when attributes differ per function.

Study notes: read together with `RISCVTargetMachine.cpp`; this header mostly marks the backend’s integration points rather than containing logic.
