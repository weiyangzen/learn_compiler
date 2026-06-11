# Research: sources/llvm-project/llvm/lib/Target/X86/X86RegisterInfo.cpp

Source group: `group-006628-99c95bcb5c0f`
Grouped report: `Docs/researches/groups/group-006628-99c95bcb5c0f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86RegisterInfo.cpp`
- Purpose: concrete `TargetRegisterInfo` implementation for X86. It drives register-class behavior, reserved/fixed register policy, callee-saved masks, frame-index elimination, base/frame/stack pointer policy, tile-shape-aware allocation hints, and APX/NDD-related register allocation constraints.
- Important symbols/configuration:
  - Hidden flags `x86-use-base-pointer` and `x86-disable-regalloc-hints-for-ndd`.
  - Constructor caches target mode flags (`Is64Bit`, `IsTarget64BitLP64`, `IsWin64`, `IsUEFI64`) and chooses `StackPtr`, `FramePtr`, `BasePtr`, `SlotSize`.
  - Register-class helpers: `getSubClassWithSubReg`, `getMatchingSuperRegClass`, `getLargestLegalSuperClass`, `getPointerRegClass`, `getCrossCopyRegClass`, `constrainRegClassToNonRex2`, `isNonRex2RegClass`.
  - ABI/calling-convention logic: `getCalleeSavedRegs`, `getCallPreservedMask`, `getIPRACSRegs`, `getCalleeSavedRegsViaCopy`.
  - Frame/stack logic: `hasBasePointer`, `canRealignStack`, `shouldRealignStack`, both `eliminateFrameIndex` overloads, `findDeadCallerSavedReg`, `getFrameRegister`.
  - AMX tile-specific logic: `getTileShape`, `isTileRegisterClass`, tile branch of `getRegAllocationHints`.
  - NDD hinting: non-tile branch of `getRegAllocationHints` adds compressibility-friendly two-address hints when APX NDD is enabled.
- Dependencies visible here:
  - `X86FrameLowering`, `X86MachineFunctionInfo`, `X86Subtarget`, `X86InstrInfo`, generated `X86GenRegisterInfo.inc`.
  - Generic codegen infrastructure: `MachineFunction`, `MachineFrameInfo`, `MachineRegisterInfo`, `RegScavenger`, `LiveRegMatrix`, `VirtRegMap`, `TileShapeInfo`.
  - IR/calling-convention data via `Function`, `Attribute`, `CallingConv`.
- Integration role:
  - Central bridge between TableGen-generated register descriptions and late machine-codegen decisions.
  - Cooperates with frame lowering for stack layout references and with register allocation for pressure limits, hints, reserved registers, and scavenging.
  - Encodes feature-sensitive behavior for AVX512, VLX, AMX, APX/EGPR, Windows/UEFI ABIs, Swift error, TLS split CSR, EH funclets.
- Risks:
  - Many behaviors are feature-gated and ABI-gated; small changes can silently perturb allocation order, spill size, or preserved-mask correctness.
  - `eliminateFrameIndex` has delicate special cases for stackmaps/patchpoints, x32 `LEA64_32r`, large 64-bit displacements, and funclet/EH paths.
  - Reserved-register logic must stay aligned with register file growth (`XMM16-31`, `R16-R31`, user-reserved regs) or allocator bugs follow.
  - Tile-shape hinting depends on opcode-based shape extraction; unsupported defining opcodes hit `llvm_unreachable`.
- Study notes:
  - Read this alongside `X86FrameLowering` and generated CSR/regclass tables.
  - The most architecture-specific hotspots are `getReservedRegs`, `getCalleeSavedRegs`, and `eliminateFrameIndex`.
  - APX support appears in three distinct places: superclass inflation blocking, supported-register counting, and non-REX2 class constraining/hinting.
