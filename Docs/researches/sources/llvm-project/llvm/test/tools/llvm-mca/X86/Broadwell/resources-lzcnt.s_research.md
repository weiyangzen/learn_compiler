# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-lzcnt.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-lzcnt.s`
- Purpose: tests `lzcnt` for `w/l/q` register and memory forms.
- Important symbols/configuration: register forms are 1 uOp, latency 3, throughput 1.00; memory forms are 2 uOps, latency 8, with load-port pressure on ports 2/3 and execution on port 1.
- Dependencies/integration: depends on BMI/LZCNT instruction scheduling in Broadwell and on correct mnemonic-width printing.
- Risks: easy to regress alongside `popcnt` because the expected metrics are structurally identical; memory penalties are part of the golden contract.
- Study notes: useful paired reading with `resources-popcnt.s` to see one-to-one modeling symmetry.
