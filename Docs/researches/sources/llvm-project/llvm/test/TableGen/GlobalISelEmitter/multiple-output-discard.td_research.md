# Research: sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/multiple-output-discard.td

Source group: `group-006990-6f0baedba971`
Grouped report: `Docs/researches/groups/group-006990-6f0baedba971_research.md`

## `sources/llvm-project/llvm/test/TableGen/GlobalISelEmitter/multiple-output-discard.td`
Purpose: extends output-discard coverage to the case where the destination MI has more defs than the source pattern, requiring synthesized dead temps for the surplus outputs. Important symbols are `THREE_OUTS`, `two_out`, and `G_TWO_OUT`; risk is incorrect def-count accounting or missing `Define|Dead` flags on the extra temp registers.
