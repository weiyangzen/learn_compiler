# Research: sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.h

Source group: `group-006595-0a904b268f08`
Grouped report: `Docs/researches/groups/group-006595-0a904b268f08_research.md`

## `sources/llvm-project/llvm/lib/Target/SystemZ/SystemZRegisterInfo.h`

- Purpose: declares SystemZ register-info interfaces, calling-convention register-policy abstractions, and a few inline helpers used across the backend.
- Important symbols/configuration: `SystemZ::even128`/`odd128` map GR128 halves to 32/64-bit subregs; `SystemZ::isHighReg` distinguishes high vs low 32-bit GPR halves; abstract `SystemZCallingConventionRegisters` defines ABI-specific register queries; concrete `SystemZXPLINK64Registers` and `SystemZELFRegisters` encode ABI register choices and frame-size/bias constants; `SystemZRegisterInfo` overrides LLVM TRI hooks like `getPointerRegClass`, `getRegAllocationHints`, `eliminateFrameIndex`, `shouldCoalesce`, and preservation queries.
- Dependencies: includes `SystemZ.h`, `TargetFrameLowering.h`, `TargetRegisterInfo.h`, and generated `SystemZGenRegisterInfo.inc`. Uses backend constants like `SystemZMC::ELFCallFrameSize`, register enums, and LLVM codegen types.
- Integration role: the header defines the ABI and register-allocation contracts that the `.cpp` implementation fulfills. The explicit calling-convention strategy object split is notable: subtargets choose a register-policy object instead of hardcoding ELF/XPLINK logic everywhere.
- Risks: inline `isHighReg` asserts if called on a non-`GR32`/`GRH32` reg, so callers must already know operand class. The ABI classes expose mutating/non-const getter style for fixed registers and frame parameters; changes here ripple widely through frame lowering and call lowering.
- Study notes: the most important conceptual detail is that ABI-specific “special registers” are abstracted behind `SystemZCallingConventionRegisters`. That explains why the `.cpp` frequently asks the subtarget for a register-policy object before choosing FP/SP/save masks.
