# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/usmlall-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/usmlall-diagnostics.s`
Negative coverage for `usmlall`, with emphasis on vector-list legality, ZA slice selector correctness, indexed-source register restrictions, slice-offset form `immf:imml`, matrix suffix validation, and lane bounds. This is one of the richer diagnostics files because `usmlall` supports plain Z operands, indexed lanes, and grouped lists on one opcode family. Integration role is to lock parser behavior for many overlapping operand shapes that could otherwise misdiagnose. Study note: the checked messages explicitly document the `4:7`-style slice syntax and its requirement that the upper bound be `immf + 3`.
