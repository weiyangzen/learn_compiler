# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/smstart.s

Source group: `group-006713-61ce7368080c`
Grouped report: `Docs/researches/groups/group-006713-61ce7368080c_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/smstart.s`
- Purpose: positive tests for `smstart`.
- Important symbols/config: checks bare `smstart`, explicit `sm`, explicit `za`, and case-insensitive keyword parsing.
- Dependencies/integration: unlike many SME files, this one intentionally assembles even without `+sme` in one `RUN` path and checks identical output.
- Risks/study notes: this implies `smstart/smstop` are treated more like system instructions than feature-hidden mnemonics in the assembler frontend.
