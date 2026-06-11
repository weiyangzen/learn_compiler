# Research: sources/llvm-project/llvm/test/MC/AVR/inst-elpm.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/AVR/inst-elpm.s`
Purpose: tests `elpm` in implicit, `Z`, and `Z+` forms under `-mattr=elpm,elpmx`, with varying destination registers. Integration role is feature-gated load-from-program-memory semantics plus post-increment encoding. Study note: it covers both zero-operand and explicit-operand parser forms.
