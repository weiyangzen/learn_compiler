# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-fma.s

Source group: `group-007127-459c20f90424`
Grouped report: `Docs/researches/groups/group-007127-459c20f90424_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/LunarlakeP/resources-fma.s`
- Purpose: massive Lunarlake-P regression for FMA-family instructions across add/sub, negated variants, alternating add-sub variants, scalar/vector widths, operand orderings (`132/213/231`), and register vs memory forms.
- Important content: the checked model is highly regular: register forms are universally 1 uOp, latency 4, throughput 2.00; YMM memory forms rise to latency 11 / throughput 2.33, while XMM/scalar memory forms are latency 10 / throughput 2.00. Resource usage is concentrated on vector ports 15/16 for compute plus 20/21/22 for memory operands.
- Integration/risk/study: this file is mainly guarding scheduler-table consistency across a very wide mnemonic surface. The key study takeaway is that mnemonic variant and operand-order suffix do not affect the Lunarlake timing model here; width and memory-vs-register do.
