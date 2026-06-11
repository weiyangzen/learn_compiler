# Research: sources/llvm-project/llvm/lib/Transforms/IPO/SampleProfileMatcher.cpp

Source group: `group-006652-462656c85d19`
Grouped report: `Docs/researches/groups/group-006652-462656c85d19_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/SampleProfileMatcher.cpp`
Purpose: stale-profile and unused-profile matcher for sample PGO. It aligns IR callsite locations with profile locations and can match renamed/new IR functions to unused profiles using basename and call-graph similarity heuristics.

Important symbols/configuration:
- Main class APIs shown: `runOnModule`, `runOnFunction`, `runStaleProfileMatching`, `functionMatchesProfile`, `UpdateWithSalvagedProfiles`, `computeAndReportProfileStaleness`.
- Matching knobs: `func-profile-similarity-threshold`, minimum function/call counts for CG matching, max salvage scale limits, `load-func-profile-for-cg-matching`.
- Stats/reporting include `NumDirectProfileMatch` plus staleness counters persisted into `llvm.stats` metadata when requested.

Dependencies:
- Uses `LongestCommonSequence` over anchor sequences.
- Depends on demangling (`ItaniumPartialDemangler`), probe descriptors/checksums, `SampleProfileReader`, `ProfileSymbolList`, `SymbolMap`, and `FunctionSamples`.

Integration role:
- `findIRAnchors` extracts IR anchors from callsites or probes; `findProfileAnchors` extracts corresponding profile anchors.
- `runStaleProfileMatching` builds an `IRToProfileLocationMap` by LCS over anchors, then fills non-anchor mappings by local delta interpolation.
- `runOnModule` also salvages totally unused profiles: finds functions without profile, tries direct demangled-basename matching, then top-down CG-based matching, and updates `FuncNameToProfNameMap`/`SymbolMap`.

Risks:
- Matching is heuristic, not proof-based; basename matches are intentionally restricted to unique basenames to reduce false positives.
- Large functions/callsite sets are skipped for compile-time control, so salvage can silently not happen.
- For probe-based mode, checksum match short-circuits many cases; imported/postlink functions rely on transferred mismatch state via attribute.
- The interpolation strategy for non-callsite locations is approximate and only grounded by anchor matches.

Study notes:
- The two separate recovery dimensions matter:
  - `SalvageUnusedProfile`: match a profile to a different function.
  - `SalvageStaleProfile`: remap locations within an already-associated function/profile.
- `recordCallsiteMatchStates` and `computeAndReportProfileStaleness` are useful for understanding how LLVM quantifies recovered vs lost samples.
