# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sha.s

Source group: `group-007180-ed80cfeb1280`
Grouped report: `Docs/researches/groups/group-007180-ed80cfeb1280_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver4/resources-sha.s`
Purpose: tests Znver4 scheduling for Intel SHA extensions, including message schedule and round instructions with register and memory operands.

Important symbols/configuration: covers `sha1msg1`, `sha1msg2`, `sha1nexte`, `sha1rnds4`, `sha256msg1`, `sha256msg2`, `sha256rnds2`; uses immediate `$3` for `sha1rnds4`. Note the checked mnemonic for `sha256rnds2` expands to a 3-operand form.

Dependencies/integration: exercises crypto/SIMD scheduler entries across FP resources, with AGU/LSU/load pressure for memory forms.

Observed model behavior: most register forms are `1` or `2` uOps with throughput between `0.50` and `2.00`; `sha256msg2` is the heaviest register form at `4` uOps. Memory forms add roughly `7` extra latency and use AGU/LSU/load resources. Resource pressure is concentrated in FP pipes, especially `Zn4FP0-3`, not ALUs.

Risks/study notes: the file is good for studying operand canonicalization in checks and for spotting which SHA instructions are modeled as multi-uOp versus simple vector ops.
