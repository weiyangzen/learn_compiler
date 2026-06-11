# Research: sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips1-wrong-error.s

Source group: `group-006927-86d24ce29060`
Grouped report: `Docs/researches/groups/group-006927-86d24ce29060_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips64r6/invalid-mips1-wrong-error.s`
Purpose: regression test for r6 rejection of obsolete/cop2 and unaligned-word instructions, with attention to current error class.
Important symbols/configuration: `bc2f/bc2t` expect `unknown instruction`; `lwl/lwr/swl/swr` and `lwc3/swc3` expect feature-gating errors; pseudo-EVA spellings `lwle/lwre/swle/swre` expect `invalid operand for instruction`.
Dependencies/integration: documents current diagnostic behavior, even when arguably “wrong” per filename.
Risks: filename explicitly says diagnostics are wrong; this is guarding current output, not ideal output.
Study notes: useful for distinguishing parser rejection from feature rejection in r6.
