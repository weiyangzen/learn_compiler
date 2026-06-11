# Research: sources/llvm-project/llvm/test/MC/Mips/micromips64r6-unsupported.s

Source group: `group-006923-802c10058220`
Grouped report: `Docs/researches/groups/group-006923-802c10058220_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips64r6-unsupported.s`
- Purpose: checks diagnostic paths for enabling microMIPS64R6 via options and directives.
- Important symbols/config: validates three cases: command-line `-mattr=+micromips -mcpu=mips64r6`, `.set micromips` under mips64r6, and switching to `.set mips64r6` / `.set arch=mips64r6` while microMIPS is active.
- Integration/risk/study notes: complements the previous file by testing directive-level state transitions, not just initial target selection.
