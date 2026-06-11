# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SampleProfileLoaderBaseUtil.cpp

Source group: `group-006695-f855aeac6683`
Grouped report: `Docs/researches/groups/group-006695-f855aeac6683_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SampleProfileLoaderBaseUtil.cpp`

- Purpose: shared utility layer for sample-profile loading, mainly coverage accounting and hot-callsite classification, plus a module marker for FS discriminators.
- Important globals/configuration:
  - `SampleProfileMaxPropagateIterations`, `SampleProfileRecordCoverage`, `SampleProfileSampleCoverage`, `NoWarnSampleUnused`, `SampleProfileUseProfi` are `cl::opt` switches used by loader/inference code.
  - `SampleProfileUseProfi` is the bridge knob enabling the Profi-based inference path elsewhere.
- Key logic:
  - `callsiteIsHot(...)` classifies inlined callsites using `ProfileSummaryInfo` and `FunctionSamples::getTotalSamples()`.
  - Behavior changes when `ProfAccForSymsInList` is true: it lowers the threshold from “hot” to “not cold.”
- `SampleCoverageTracker` responsibilities:
  - `markSamplesUsed(...)` records sample-record usage keyed by `(FunctionSamples*, LineLocation)` and increments `TotalUsedSamples` only the first time a record is marked.
  - `countUsedRecords`, `countBodyRecords`, `countBodySamples` recurse through inline callsite samples, but only for hot callsites.
  - `computeCoverage(...)` returns integer percentage with an assertion that used does not exceed total.
- Dependencies:
  - `FunctionSamples` and `ProfileSummaryInfo` are the main profile-facing abstractions.
  - Module-level helper `appendToUsed` from `ModuleUtils` is used to preserve a synthetic global.
- Integration role:
  - Coverage tracker supports diagnostics about profile-to-IR matching quality.
  - `createFSDiscriminatorVariable(Module *)` adds `__llvm_fs_discriminator__` as a weak ODR global and places it in `llvm.used` so downstream passes/tooling know FS discriminators were consumed.
- Risks / invariants:
  - Hotness recursion intentionally skips cold inlined callees; coverage metrics here are “applied/hot subset,” not raw profile totals.
  - Coverage is counted per source location record, not per application site.
  - The FS discriminator marker is module-global and idempotent by name check.
- Study notes:
  - This file is utility glue, but it affects optimization behavior indirectly through hotness decisions and profile coverage warnings.
