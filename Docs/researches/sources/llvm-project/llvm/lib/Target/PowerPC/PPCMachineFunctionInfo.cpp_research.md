# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineFunctionInfo.cpp

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCMachineFunctionInfo.cpp`
- Purpose: out-of-line implementation for PowerPC `MachineFunctionInfo` utilities and XCOFF traceback parameter encoding.
- Important symbols:
  - Hidden CLI: `ppc-disable-non-volatile-cr` seeds default per-function policy.
  - Symbol factories: `getPICOffsetSymbol`, `getGlobalEPSymbol`, `getLocalEPSymbol`, `getTOCOffsetSymbol`.
  - ABI metadata helpers: `appendParameterType`, `getParmsType`, `getVecExtParmsType`, `isLiveInSExt`, `isLiveInZExt`.
- Dependencies:
  - Uses `DataLayout`, `MCContext`, `Twine`, and `llvm::XCOFF::TracebackTable` constants.
- Integration role: stores per-function ABI/frame/calling-convention metadata and produces backend-internal symbols used later during emission.
- Risks:
  - Parameter-type bit packing is width-limited to 32 bits and truncates once full.
  - Naming functions depend on `FunctionNumber`; symbol stability follows machine-function numbering, not IR names.
- Study notes:
  - `getParmsType` encoding differs depending on whether vector params exist.
  - `clone` delegates to `cloneInfo<PPCFunctionInfo>` with no custom remap logic.
