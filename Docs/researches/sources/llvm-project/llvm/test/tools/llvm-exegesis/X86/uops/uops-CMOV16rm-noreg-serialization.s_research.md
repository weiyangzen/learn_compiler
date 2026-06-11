# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-CMOV16rm-noreg-serialization.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/X86/uops/uops-CMOV16rm-noreg-serialization.s`
Purpose: regression for serializing `RegNo 0` as `%noreg` in benchmark YAML. Important bits: `CMOV16rm` instruction string must explicitly contain `%noreg` placeholders instead of empty operands. Dependencies/integration: YAML serializer correctness for absent registers. Risks/study notes: narrow but high-signal serialization test.
