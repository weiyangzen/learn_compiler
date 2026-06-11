# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineFunctionInfo.h

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineFunctionInfo.h`
- Purpose: declares `PPCFunctionInfo`, the PowerPC-specific `MachineFunctionInfo` payload carried through machine codegen.
- Important symbols/state:
  - Frame-slot indices: frame pointer, return address, base pointer, PIC base pointer, ROP hash, CR spill, varargs.
  - Prologue/epilogue and ABI flags: `MustSaveLR`, `MustSaveTOC`, `ShrinkWrapDisabled`, `SpillsCR`, `UsesTOCBasePtr`, `UsesPICBase`, `AIXFuncUseTLSIEForLD`, `AIXFuncTLSModelOptInitDone`.
  - Calling-convention bookkeeping: counts and `ParamtersType` vector, `LiveInAttrs`, `MustSaveCRs`.
  - Public query/update API is mostly simple inline getters/setters.
- Dependencies:
  - `MachineFunctionInfo`, `TargetCallingConv`, `SmallVector`, `ISD::ArgFlagsTy`, `Register`.
- Integration role: central cross-pass storage for PPC frame lowering, ABI emission, TLS model handling, and later peephole/prologue decisions.
- Risks:
  - State is mutable and spread across many passes; correctness depends on passes setting flags consistently.
  - `ParamtersType` name typo is part of API/storage and therefore sticky.
- Study notes:
  - `mustSaveTOC` is later consumed by prologue generation and is set by MI peephole profitability logic.
  - Live-in sign/zero-extension attributes are retained explicitly for later machine optimizations.
