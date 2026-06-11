# Research: sources/llvm-project/llvm/lib/Target/X86/AsmParser/X86Operand.h

Source group: `group-006609-b94c37f28f75`
Grouped report: `Docs/researches/groups/group-006609-b94c37f28f75_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/AsmParser/X86Operand.h`
- Purpose: concrete parsed-operand representation for X86 asm, bridging textual parse results to TableGen matcher predicates and final `MCInst` operand emission.
- Core type: `struct X86Operand final : MCParsedAsmOperand` with `KindTy` variants `Token`, `Register`, `Immediate`, `Memory`, `Prefix`, `DXRegister`.
- Stored metadata includes source locations, symbol name / frontend declaration hooks (`SymName`, `OpDecl`), `AddressOf`, `UseUpRegs`, and memory-shape details in `MemOp` such as `SegReg`, `Disp`, `BaseReg`, `DefaultBaseReg`, `IndexReg`, `Scale`, `Size`, `ModeSize`, `FrontendSize`, `MaybeDirectBranchDest`.
- Matcher-facing API is extensive: immediate predicates (`isImmSExt...`, `isImmUnsigned...`), memory form predicates (`isMem8/16/...`, `isAbsMem`, `isMemOffs*`, VSIB helpers like `isMem32_RC128X`), register-class checks (`isGR32orGR64`, `isVectorReg`, mask-pair helpers), and string-op shape checks (`isSrcIdx*`, `isDstIdx*`).
- Emission helpers (`addRegOperands`, `addImmOperands`, `addMemOperands`, `addAbsMemOperands`, `addSrcIdxOperands`, etc.) translate this parsed form into the exact operand layout expected by `MCInst` and the X86 encoder. `addMemOperands` emits the canonical five-field x86 addressing tuple.
- Factory constructors (`CreateToken`, `CreateReg`, `CreateImm`, `CreateMem`, `CreatePrefix`, `CreateDXReg`) centralize setup and encode invariants: generalized memory requires at least one non-displacement component; scale must be 1/2/4/8.
- Dependency surface: uses `X86AsmParserCommon.h` for range tests, `X86IntelInstPrinter` for debug printing, target register metadata from `X86MCTargetDesc.h`, LLVM MC core types, and `getX86SubSuperRegister`/`X86MCRegisterClasses`.
- Integration role: this is the shared contract between handwritten parser code and generated matcher code from `X86GenAsmMatcher.inc`. Most parsing decisions in `X86AsmParser.cpp` become durable only when encoded into `X86Operand` flags and shape predicates here.
- Risks and study notes: many matcher outcomes depend on subtle boolean methods here, especially unsized memory, moffset, VSIB, and branch-destination distinctions. If parser state and these predicates drift apart, instruction matching can become ambiguous or select wrong encodings without obvious compile-time failures.
