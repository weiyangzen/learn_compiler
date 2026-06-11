# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-popcnt.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-popcnt.s`
- Purpose: tests `popcnt` for `w/l/q` register and memory forms.
- Important symbols/configuration: identical shape to `lzcnt`: register forms are 1 uOp, latency 3, throughput 1.00; memory forms are 2 uOps, latency 8.
- Dependencies/integration: validates Broadwell scalar bit-count modeling and canonical width-specific mnemonics.
- Risks: changes to shared bit-manipulation scheduling logic would likely affect both this file and `resources-lzcnt.s`.
- Study notes: good sanity pair with `lzcnt`; same port usage suggests a shared execution class in the backend model.
