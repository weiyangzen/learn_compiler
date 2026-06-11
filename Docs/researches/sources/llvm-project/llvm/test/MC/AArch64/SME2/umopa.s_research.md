# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/umopa.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/umopa.s`
Positive MC test for `umopa`, a compact set of encodings over `za0.s`..`za3.s`, restricted predicates, and halfword vector operands. The `RUN` lines cover assembly, object disassembly, disabled-feature rejection, and round-trip encoding printing, so this file anchors both encoder and pretty-printer behavior. Dependencies are standard MC test tools with only `+sme2` required. Risk/study note: coverage is intentionally narrow compared with the instruction space; it exercises representative predicate/register combinations but not diagnostics or aliasing.
