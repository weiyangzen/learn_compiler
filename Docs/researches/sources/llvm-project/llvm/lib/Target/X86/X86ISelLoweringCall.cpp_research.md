# Research: sources/llvm-project/llvm/lib/Target/X86/X86ISelLoweringCall.cpp

Source group: `group-006619-12e0e80e9335`
Grouped report: `Docs/researches/groups/group-006619-12e0e80e9335_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86ISelLoweringCall.cpp`
- Purpose: implements X86 ABI lowering for formal args, calls, returns, varargs, tail calls, stack guards, and several target memory/alignment decisions.
- Important symbols/config:
  - Diagnostics: `errorUnsupported` emits non-fatal backend diagnostics for unsupported ABI/codegen cases.
  - Calling-convention helpers: `shouldDisableRetRegFromCSR`, `shouldDisableArgRegFromCSR`, `handleMaskRegisterForCallingConv`, `hasCalleePopSRet`, `canGuaranteeTCO`, `mayTailCallThisCC`, `shouldGuaranteeTCO`.
  - Mask/vector ABI handling: `lowerMasksToReg`, `lowerRegToMasks`, `Passv64i1ArgInRegs`, `getv64i1Argument`; these are critical for AVX512 `v*i1` passing/returning.
  - Core entry points: `getRegisterTypeForCallingConv`, `getNumRegistersForCallingConv`, `getVectorTypeBreakdownForCallingConv`, `getSetCCResultType`, `getByValTypeAlignment`, `getOptimalMemOpType`, `allowsMemoryAccess`, `LowerFormalArguments`, `LowerCall`, `LowerReturn`, `LowerCallResult`.
  - Varargs support is factored into `VarArgsLoweringHelper`, which creates va_start state, spills live arg regs, and forwards musttail register params.
  - Tail-call machinery: `EmitTailCallLoadRetAddr`, `EmitTailCallStoreRetAddr`, `ByValNeedsCopyForTailCall`, `isEligibleForSiblingCallOpt`, `GetAlignedArgumentStackSize`.
  - Security/runtime integration: `getIRStackGuard`, `insertSSPDeclarations`, `getSafeStackPointerLocation` customize TLS/global stack-protector and SafeStack slots per OS/code model.
- Dependencies: uses `X86CallingConv.h`, frame lowering, machine-function info, jump tables, WinEH, ObjCARC, CFGuard, module flags, and `X86Subtarget` feature predicates extensively.
- Integration role: this is the ABI-heavy implementation behind many declarations in `X86ISelLowering.h`; it bridges IR call semantics to concrete X86 register/stack protocol and feeds later MachineInstr passes with correct CSR masks, callsite metadata, tail-call flags, and frame info.
- Risks:
  - Tail-call legality is complex and spread across ABI compatibility, PIC/GOT behavior, sret semantics, reg masks, stack offsets, and musttail forwarding.
  - 32/64-bit, SysV/Win64, x87/SSE, AVX512-mask, and byval/inalloca/preallocated paths all diverge; cross-product regressions are likely.
  - Several paths recover from unsupported cases by diagnosing and rewriting registers to avoid asserts; correctness depends on later code tolerating that degraded path.
  - `MatchingStackOffset`/copy-elision logic assumes precise frame-object provenance; MIR or lowering changes can silently invalidate sibling-call eligibility.
- Study notes: follow one end-to-end path at a time: formal args, outgoing args, call emission, then result copy-out. The comments around sret, varargs, and tail calls are high-value because they explain why seemingly redundant chain/glue sequencing exists.
