# Research: sources/llvm-project/llvm/test/MC/ARM/relocated-mapping.s

Source group: `group-006909-b78c77b60b9a`
Grouped report: `Docs/researches/groups/group-006909-b78c77b60b9a_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/relocated-mapping.s`
Implementation-detail test ensuring relocated data emitted with `.word somewhere` still causes `$d` mapping symbols between `$a` code regions. The key sequence is `add`, `.word`, `add`, with symbol table checks for `$a`, `$d`, `$a`. Integration role is MC streamer mapping-symbol correctness even when emission bypasses raw-byte APIs.
