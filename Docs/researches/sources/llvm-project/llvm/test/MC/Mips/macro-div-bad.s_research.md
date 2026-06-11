# Research: sources/llvm-project/llvm/test/MC/Mips/macro-div-bad.s

Source group: `group-006921-9368bda890ca`
Grouped report: `Docs/researches/groups/group-006921-9368bda890ca_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/macro-div-bad.s`
- Purpose/config/deps/integration: Bad-path test for 32-bit signed `div` pseudos on R6 vs non-R6 CPUs. It asserts that R6 rejects the macro form and that older CPUs warn on zero divisor and zero-by-zero cases.
- Risks/study notes: This locks in policy rather than encoding, especially the distinction between “feature not enabled” and warning-only behavior. Useful when tracing why legacy divide pseudos still exist outside R6.
