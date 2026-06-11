# Research: sources/llvm-project/llvm/test/MC/ARM/ra-auth-code-errors.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/ra-auth-code-errors.s`
Negative unwind-directive test for the pseudo-register `ra_auth_code` inside `.save` and `push` register lists. It expects exact source-location diagnostics for illegal standalone/range uses and a duplicate-register warning in one mixed list case. Integration-wise this validates parser rules for pseudo-registers in exception/unwind metadata contexts.
