# Research: sources/llvm-project/llvm/unittests/Frontend/OpenMPDirectiveNameTest.cpp

Source group: `group-007244-73d5bacb14df`
Grouped report: `Docs/researches/groups/group-007244-73d5bacb14df_research.md`

## `sources/llvm-project/llvm/unittests/Frontend/OpenMPDirectiveNameTest.cpp`
- Purpose: tests OpenMP directive spelling differences across spec versions, especially 5.2 vs 6.0 underscore/space changes, and reverse lookup with supported version ranges.
- Important symbols: `Expected52()`, `Expected60()`, `VersionTest`, `getOpenMPDirectiveName`, `getOpenMPDirectiveKindAndVersions`.
- Dependencies: `DenseMap`, `OMP.h`, `gtest`.
- Integration role: protects the versioned directive-name mapping layer that frontends/parsers use when accepting or printing OpenMP syntax.
- Risks: coverage is targeted to directives whose spellings changed; unchanged directives are not revalidated here; tests assert version-range properties but not all range edges.
- Study notes: this is the clearest place to see the 5.2-to-6.0 naming migration from spaced forms like `target data` to underscored forms like `target_data`.
