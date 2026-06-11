# Research: sources/llvm-project/llvm/lib/Target/X86/X86RegisterInfo.h

Source group: `group-006628-99c95bcb5c0f`
Grouped report: `Docs/researches/groups/group-006628-99c95bcb5c0f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86RegisterInfo.h`
- Purpose: declaration surface for X86 register-info policy and the cached target/register-pointer state used by codegen.
- Important symbols/configuration:
  - Cached mode fields: `Is64Bit`, `IsTarget64BitLP64`, `IsWin64`, `IsUEFI64`, `SlotSize`, `StackPtr`, `FramePtr`, `BasePtr`.
  - Public API exposes:
    - register-class queries (`getMatchingSuperRegClass`, `getSubClassWithSubReg`, `getLargestLegalSuperClass`, `getPointerRegClass`, `getCrossCopyRegClass`);
    - ABI preservation (`getCalleeSavedRegs`, `getIPRACSRegs`, `getCallPreservedMask`, `getNoPreservedMask`, `getDarwinTLSCallPreservedMask`);
    - fixed/reserved register and argument checks;
    - frame-index elimination and stack/base-pointer policy;
    - register-allocation hints and non-REX2 class constraining;
    - simple accessors for stack/frame/base registers and slot size.
  - `eliminateFrameIndicesBackwards()` is explicitly overridden to `false` because X86 stack-adjust logic depends on forward block order.
  - `requiresRegisterScavenging()` is always `true`.
- Dependencies visible here:
  - Inherits generated `X86GenRegisterInfo`.
  - Uses `MachineFunction`, `TargetRegisterInfo`, `VirtRegMap`, `LiveRegMatrix`.
- Integration role:
  - Defines the contract implemented in `X86RegisterInfo.cpp` and consumed throughout X86 backend passes.
  - Keeps target-specific policy in one subclass while reusing generated register metadata from TableGen.
- Risks:
  - Comments document subtle semantics, especially `getFrameRegister()` vs `getFramePtr()`.
  - The header exposes many methods whose correctness depends on external passes honoring ordering and scavenging assumptions.
- Study notes:
  - Good orientation file before diving into the `.cpp`; it groups responsibilities cleanly.
  - The accessor split between stack/frame/base pointers is important for understanding later frame-index rewriting.
