# Research: sources/llvm-project/llvm/lib/Transforms/Instrumentation/IndirectCallPromotion.cpp

Source group: `group-006666-6b9e9613a8ba`
Grouped report: `Docs/researches/groups/group-006666-6b9e9613a8ba_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Instrumentation/IndirectCallPromotion.cpp`
Purpose: turns profiled indirect calls into guarded direct calls, using either plain callee comparison or vtable-based comparison for virtual dispatch.

Important symbols/configuration:
- Debug/tuning flags include `DisableICP`, `ICPCutOff`, `ICPCSSkip`, `ICPAllowDecls`, `ICPAllowHotOnly`, `ICPAllowCandidateSkip`, `ICPLTOMode`, `ICPSamplePGOMode`, `ICPCallOnly`, `ICPInvokeOnly`, `ICPVTablePercentageThreshold`, `ICPMaxNumVTableLastCandidate`, `ICPIgnoredBaseTypes`.
- `IndirectCallPromoter` owns candidate selection and transformation.
- `PromotionCandidate` stores target function/count and, for virtual calls, associated vtable GUID counts plus address points.
- `computeVirtualCallSiteTypeInfoMap()` precomputes virtual-call metadata from `llvm.type.test` users and devirtualization analysis.
- Core transforms: `tryToPromoteWithFuncCmp`, `tryToPromoteWithVTableCmp`, `pgo::promoteIndirectCall`.

Dependencies/integration:
- Reads value profiling metadata via `ICallPromotionAnalysis` and `getValueProfDataFromInst`.
- Uses `InstrProfSymtab` to resolve profiled GUIDs to `Function` or `GlobalVariable`.
- Integrates with devirtualization/type metadata utilities: `findDevirtualizableCallsForTypeTest`, `PGOIndirectCallVisitor::tryGetVTableInstruction`, `getFunctionAtVTableOffset`, `MD_type` metadata.
- Updates profile metadata after transformation with `annotateValueSite`; in SamplePGO mode it also annotates created direct calls.

Risks:
- Candidate selection is greedy and stops at first non-promotable target unless `ICPAllowCandidateSkip` is enabled.
- Vtable-based promotion assumes profile consistency between function counts and vtable counts; if `CandidateVTableCount` falls below the percentage threshold, it bails out.
- `tryToPromoteWithVTableCmp()` subtracts from `ICallProfDataRef[Index].Count` using `std::max(...)`, which saturates to zero aggressively; worth double-checking because it is easy to misread as a bug-prone update.
- Instruction sinking after vtable compare is intentionally conservative and can miss opportunities when memory writes or multi-block uses exist.
- Symbol resolution can fail under cross-binary/sample-profile mismatch or ThinLTO import differences; the pass emits remarks and skips.

Study notes:
- Virtual-call support is layered on top of ordinary ICP rather than replacing it.
- Profitability is not purely count-based; it also caps number of vtable comparisons because each extra compare extends the hot path.
- Metadata maintenance is a major part of correctness: both callsite function profiles and vtable load profiles are rewritten after promotion.
