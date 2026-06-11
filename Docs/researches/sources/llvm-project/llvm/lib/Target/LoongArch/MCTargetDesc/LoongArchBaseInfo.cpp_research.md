# Research: sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchBaseInfo.cpp

Source group: `group-006525-de42f10981c8`
Grouped report: `Docs/researches/groups/group-006525-de42f10981c8_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/MCTargetDesc/LoongArchBaseInfo.cpp`
- Purpose: implements LoongArch MC/backend helpers for ABI selection and a fixed base-pointer register choice.
- Important symbols: `checkABIStandardized`, `getTripleABI`, `computeTargetABI`, `getTargetABI`, `getBPReg`.
- Dependencies: `Triple` environment decoding, `FeatureBitset` feature gates (`FeatureBasicF`, `FeatureBasicD`), and `errs()` for user-visible warnings.
- Integration role: central ABI resolver used by streamers/backends to turn target triple, `-target-abi`, and enabled ISA features into one ABI enum; `getBPReg()` hardwires the realignment base pointer to `R31`.
- Risks: behavior is warning-heavy and fallback-driven; invalid ABI strings, feature/triple mismatches, or non-standardized ABIs silently continue after warnings. `llvm_unreachable` assumes enum coverage stays synchronized.
