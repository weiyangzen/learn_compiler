# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/bad-input.s

Source group: `group-007183-a689a069dd49`
Grouped report: `Docs/researches/groups/group-007183-a689a069dd49_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/bad-input.s`
Purpose: negative CLI/parser test for invalid assembly combined with `-skip-unsupported-instructions` modes. It asserts that parse failures never produce a `Total Cycles:` summary, and that the error changes from “assembly input parsing had errors” to “no assembly instructions found” when parse-failure lines are skipped away. Risk: diagnostic strings are exact-match brittle.
