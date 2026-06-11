# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1w-diagnostics.s

Source group: `group-006741-49ecd21ea942`
Grouped report: `Docs/researches/groups/group-006741-49ecd21ea942_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2p1/ldnt1w-diagnostics.s`
Purpose: negative coverage for `ldnt1w` word non-temporal loads. Symbols/config: same structure as `ldnt1h-diagnostics`, but validates `.s` element types and `lsl #3` syntactic rejection patterns plus `mul vl` immediate range checks. Deps/integration: exercises MC operand validation for SVE2.1 load-list rules. Risks/study: confirms that vector-list alignment rules are independent of element width naming.
