# Research: sources/llvm-project/llvm/lib/Target/PowerPC/PPC.td

Source group: `group-006545-ed8b09264df2`
Grouped report: `Docs/researches/groups/group-006545-ed8b09264df2_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/PPC.td`
- Purpose: top-level TableGen description for the PowerPC target: subtarget features, predicates, processor models, relation maps, parser/printer config, and target definition.
- Important symbols/configuration: large feature set (`FeatureVSX`, `FeatureP10Vector`, `FeaturePrefixInstrs`, `FeaturePCRelativeMemops`, `FeatureMMA`, AIX/TLS/function-level features, fusion flags); predicate defs (`IsPPC64`, `HasVSX`, `PrefixInstrs`, etc.); `ProcessorFeatures` staged inheritance for P7/P8/P9/P10/P11/future; processor model declarations; relation maps like `getRecordFormOpcode` and `getAltVSXFMAOpcode`.
- Dependencies: includes LLVM `Target.td`, PPC register/schedule/calling-convention/pfm files, and generated downstream consumers such as asm writers/parsers and MC helpers.
- Integration role: central declarative source from which much of the PPC backend is generated, including instruction predicates, feature gating, processor selection, scheduling hookups, and target identity.
- Risks: feature inheritance is intentionally layered; adding a new CPU or ISA flag in the wrong list changes many processors implicitly. Some “features” are really codegen-policy switches (`FeatureAIXLocalExecTLS`, `FeaturePredictableSelectIsExpensive`), so semantic and performance behavior are mixed in the same mechanism.
- Study notes: the file clearly separates architectural capability, OS/ABI policy, and implementation-specific tuning. For prefixed/PC-relative work, the key path is `FeatureISA3_1` -> `FeaturePrefixInstrs` -> `FeaturePCRelativeMemops` -> processor feature lists such as `P10Features`.
