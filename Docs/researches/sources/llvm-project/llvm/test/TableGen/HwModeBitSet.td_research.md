# Research: sources/llvm-project/llvm/test/TableGen/HwModeBitSet.td

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/HwModeBitSet.td`
Purpose: tests coexistence of multiple `HwMode` attributes across register info, value types, and encoding info. Important symbols are `Feat1`, `Feat2`, `TestMode*`, `ValueTypeByHwMode`, `RegInfoByHwMode`, `SubRegRangeByHwMode`, and `EncodingByHwMode`; dependency is `Target.td`. Integration role: verifies generated hw-mode bitsets, per-domain `getHwMode()` filtering, and fallback-to-default behavior for unrelated mode domains. Risk/study note: this is a dense reference for how one target can use overlapping mode spaces without conflating them.
