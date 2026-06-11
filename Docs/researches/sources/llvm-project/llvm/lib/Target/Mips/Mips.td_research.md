# Research: sources/llvm-project/llvm/lib/Target/Mips/Mips.td

Source group: `group-006531-7dfbfbd74aa5`
Grouped report: `Docs/researches/groups/group-006531-7dfbfbd74aa5_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/Mips.td`
- Purpose: top-level TableGen entry point for the MIPS target, including feature modeling, predicate composition, processor definitions, and inclusion of subordinate `.td` files.
- Important symbols/configuration: `PredicateControl`, `AdditionalRequires`, the long list of `SubtargetFeature`s (`FeatureMips32r2`, `FeatureMicroMips`, `FeatureMips16`, `FeatureVirt`, etc.), predicate defs like `IsPTR64bit`, `UseCompactBranches`, `Proc`/processor models, and target objects `MipsAsmParser`, `MipsAsmWriter`, `Mips`.
- Dependencies: includes `Target.td` and pulls in the core backend TD files (`MipsRegisterInfo.td`, `MipsInstrInfo.td`, calling conv, register banks, combine, schedules, pfm counters).
- Integration role: this is the root of generated target metadata. It defines the feature lattice that all instruction predicates in microMIPS/MIPS16 TD files rely on.
- Risks: feature inheritance is dense and cumulative, so accidental changes can alter large predicate sets; `PredicateControl` makes predicate composition flexible but can hide where a final `Predicates` list comes from.
- Study notes: understand this file before reading instruction defs; most `ISA_*` and mode predicates used elsewhere are grounded in the feature graph here.
