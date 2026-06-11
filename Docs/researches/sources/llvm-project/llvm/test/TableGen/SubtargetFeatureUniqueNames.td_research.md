# Research: sources/llvm-project/llvm/test/TableGen/SubtargetFeatureUniqueNames.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SubtargetFeatureUniqueNames.td`
Negative uniqueness test for `SubtargetFeature` names. Two records with the same feature string `"NameA"` must trigger a duplicate-definition error with note chaining; dependency is `llvm/Target/Target.td`. Integration role is protecting feature-name lookup tables from ambiguous keys.
