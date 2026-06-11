# Research: sources/llvm-project/llvm/test/MC/VE/data-size-error.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/data-size-error.s`
Negative literal-size test for VE data directives (`.byte/.short/.word/.int/.long/.quad/.llong`) plus malformed trailing tokens. Dependencies are assembler expression evaluation, directive width limits, and diagnostics. Role is protecting overflow checking and parser rejection in data-directive handling. Study note: `.word` has a slightly different diagnostic wording than others, which this file intentionally freezes.
