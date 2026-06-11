# Research: sources/llvm-project/llvm/test/TableGen/SubRegsAndAliases.td

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/SubRegsAndAliases.td`
Register-info debug test for regunit allocation across subregisters and aliases. Using `SubRegIndex`es `lo`/`hi` and registers `A/B/C/D`, it checks how subregs, aliased subregs, and aliased superregs contribute regunits under `-gen-register-info`; dependency is `llvm/Target/Target.td`. Risk focus is incorrect register-unit sharing, which directly affects liveness and allocation.
