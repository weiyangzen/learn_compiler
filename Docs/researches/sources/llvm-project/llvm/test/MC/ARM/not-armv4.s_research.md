# Research: sources/llvm-project/llvm/test/MC/ARM/not-armv4.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/not-armv4.s`
Negative diagnostic test ensuring newer instructions are rejected for `armv4-unknown-unknown`. Key cases are `clz`, `rbit`, `movw`, and a large-immediate `mov`, with expected alternative notes such as `armv5t`, `armv6t2`, or `thumb2`. Its role is to keep architecture-requirement diagnostics stable and multi-cause error reporting informative.
