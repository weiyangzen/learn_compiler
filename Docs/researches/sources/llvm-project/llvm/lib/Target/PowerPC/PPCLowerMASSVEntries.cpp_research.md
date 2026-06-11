# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPCLowerMASSVEntries.cpp

Source group: `group-006555-23b6f09740f9`
Grouped report: `Docs/researches/groups/group-006555-23b6f09740f9_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPCLowerMASSVEntries.cpp`
- Purpose: `ModulePass` that rewrites generic MASSV vector-library declarations/calls into subtarget-specific PowerPC entry points, e.g. generic MASSV names to `*_P8`, `*_P9`, or `*_P10`.
- Important symbols:
  - `MASSVFuncs[]` is auto-populated from `VecFuncs.def`.
  - `getCPUSuffix` maps `PPCSubtarget` capability/AIX ABI to suffix strings.
  - `handlePowSpecialCases` rewrites `__powf4`/`__powd2` calls with exponents `0.25` or `0.75` to `llvm.pow` intrinsics when fast-math flags permit.
  - `lowerMASSVCall` updates callsites via `Module::getOrInsertFunction`.
- Dependencies:
  - Requires `TargetTransformInfoWrapperPass`; fetches `PPCTargetMachine` via `TargetPassConfig`.
  - Uses per-caller-function subtarget lookup, so the same module may get different lowered names at different callsites if subtargets differ.
- Integration role: library-call canonicalization before later optimization/codegen, ensuring vector math calls resolve to ABI/subtarget-specific MASSV entries.
- Risks:
  - Only declaration users that are direct `CallInst`s are rewritten.
  - `getCPUSuffix` hard-fails for unsupported minimum subtargets.
  - `lowerMASSVCall` skips dead calls (`use_empty`), so unused decls remain.
- Study notes:
  - The pass changes call targets, not just declarations.
  - Power special-case lowering depends on `hasNoInfs`, `hasApproxFunc`, and for `0.25`, also `hasNoSignedZeros`.
