# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVIndirectBranchTracking.cpp

Source group: `group-006565-d82b6f9f487e`
Grouped report: `Docs/researches/groups/group-006565-d82b6f9f487e_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVIndirectBranchTracking.cpp`
- Purpose: machine-function pass that inserts LPAD markers (`AUIPC x0, imm20`) at indirect branch/call landing sites for RISC-V control-flow protection.
- Important symbols: `RISCVIndirectBranchTracking`, hidden CLI option `-riscv-landing-pad-label`, `emitLpad`, `isCallReturnTwice`, `createRISCVIndirectBranchTrackingPass`.
- Behavior: runs only when `RISCVMachineFunctionInfo::hasCFProtectionBranch()` is set. It inserts LPAD at function entry when the function is externally reachable (`hasAddressTaken` or non-local linkage), at address-taken basic blocks, and after calls to `returns_twice` functions. It also raises function/block alignment to `Align(4)` when LPAD is inserted.
- Dependencies: uses `RISCVInstrInfo` for `AUIPC`, `RISCVMachineFunctionInfo` for CF-protection enablement, `MachineFunctionPass`/`MachineInstrBuilder`, and function attributes from IR metadata.
- Integration role: this is a late machine-level hardening pass. It depends on prior lowering having preserved address-taken basic blocks and call information accurately. The emitted LPAD instruction becomes part of the final binary landing-pad scheme.
- Risks: correctness depends on complete identification of indirect targets and `returns_twice` call sites. The fixed-label option is fatal if the label exceeds 20 bits. Inserting after a call assumes the next insertion point is valid and that later passes preserve the marker semantics.
- Study notes: the chosen LPAD encoding is intentionally non-semantic (`AUIPC` to `x0`) and functions as a landing signature. The pass is small, so the interesting part is where `hasCFProtectionBranch()` is set and how assembler/linker/runtime consume the LPAD convention.
