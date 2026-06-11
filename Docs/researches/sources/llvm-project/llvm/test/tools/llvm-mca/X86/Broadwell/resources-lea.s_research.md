# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-lea.s

Source group: `group-007097-cc3f3e5040d7`
Grouped report: `Docs/researches/groups/group-007097-cc3f3e5040d7_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-lea.s`
- Purpose: broad combinatorial test for `lea` addressing forms over destination widths, base/index choices, scales, and displacements (`0`, `-16`, `1024`).
- Important symbols/configuration: every checked form is expected to be 1 uOp, latency 1, throughput 0.50, with pressure split between `BWPort1` and `BWPort5`.
- Dependencies/integration: verifies address-generation simplification and canonical printed syntax (`leaw/leal/leaq`) in Broadwell tables.
- Risks: this file assumes Broadwell does not distinguish “simple” versus “complex” LEA forms in this subset; if backend modeling starts differentiating scales/displacements, many lines will change.
- Study notes: helpful for seeing that these tests validate not just performance but also assembler normalization, since several textual inputs map to the same printed instruction form.
