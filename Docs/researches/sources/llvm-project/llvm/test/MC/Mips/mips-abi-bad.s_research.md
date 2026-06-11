# Research: sources/llvm-project/llvm/test/MC/Mips/mips-abi-bad.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/mips-abi-bad.s`
- Purpose: malformed directive diagnostics for `.module fp=...` and `.set fp=...`.
- Important symbols/config: checks unsupported `fp=3`, trailing junk after `.set fp=xx`, missing option identifiers, and numeric `.module` argument misuse.
- Integration/risk/study notes: parser-only coverage for ABI/module directives; useful when touching MIPS directive grammar.
