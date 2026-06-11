# Research: sources/llvm-project/llvm/lib/Transforms/Utils/SizeOpts.cpp

Source group: `group-006697-06dfe08f4139`
Grouped report: `Docs/researches/groups/group-006697-06dfe08f4139_research.md`

## `sources/llvm-project/llvm/lib/Transforms/Utils/SizeOpts.cpp`
Purpose: defines PGSO-related command-line toggles and the public `shouldOptimizeForSize` entry points for functions and basic blocks.

Important symbols/configuration:
- `EnablePGSO`, `PGSOLargeWorkingSetSizeOnly`, `PGSOColdCodeOnly`, and the PGO-mode-specific cold-code flags gate profile-guided size optimization behavior.
- `ForcePGSO`, `PgsoCutoffInstrProf`, `PgsoCutoffSampleProf` expose override/cutoff knobs.
- `BasicBlockBFIAdapter` is a thin adapter around `ProfileSummaryInfo` queries that require `BlockFrequencyInfo`.
- `shouldOptimizeForSize(const Function*)` and `shouldOptimizeForSize(const BasicBlock*)` fast-path `hasOptSize()` before delegating to shared impls declared elsewhere.

Dependencies:
- `ProfileSummaryInfo`-style APIs are used indirectly through the adapter.
- `BlockFrequencyInfo` is required for call-graph/block hotness and coldness queries.

Integration role:
- Shared utility layer for passes that need a uniform “optimize for size?” decision incorporating explicit `optsize` and profile data.

Risks:
- Behavior is heavily controlled by hidden global flags, so pipeline behavior can change silently via CLI.
- This file only wraps the real policy functions; understanding full behavior requires the corresponding impls in headers/other translation units.

Study notes:
- Start from the two exported `shouldOptimizeForSize` overloads.
- Treat `BasicBlockBFIAdapter` as plumbing for templated/shared logic rather than a policy source.
