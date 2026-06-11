# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFeatures.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaFeatures.td`
- Declares Xtensa subtarget features and derived predicates for ISA options, interrupts, caches, atomics, TLS, and misc extensions.
- Important symbols: `FeatureDensity`, `FeatureSingleFloat`, `FeatureWindowed`, `FeatureMAC16`, `FeatureTHREADPTR`, `FeatureS32C1I`, `FeatureForcedAtomics`, `HasAtomicLdSt`, and per-level interrupt/timer features.
- Dependencies: these `SubtargetFeature`/`Predicate` definitions are consumed by generated subtarget code and instruction predicates in `.td` files.
- Integration role: central feature gating for instruction availability, ABI variants, atomics, TLS lowering, and processor definitions.
- Risks: `FeatureForcedAtomics` explicitly states ABI incompatibility across boundaries; `HasAtomicLdSt` broadens atomic load/store legality without necessarily enabling CAS; feature names must match subtarget accessor methods exactly.
- Study notes: start here when a pattern/instruction is guarded by `Requires<[...]>`; it defines the architectural contract for almost every other Xtensa TableGen file.
