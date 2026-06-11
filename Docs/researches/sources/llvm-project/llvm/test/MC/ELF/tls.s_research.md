# Research: sources/llvm-project/llvm/test/MC/ELF/tls.s

Source group: `group-006914-abe8b983eb1b`
Grouped report: `Docs/researches/groups/group-006914-abe8b983eb1b_research.md`

## `sources/llvm-project/llvm/test/MC/ELF/tls.s`
Purpose: x86_64 counterpart to TLS symbol typing, also checking that a section with `T` flag gives a local TLS symbol (`foobar`). Integration role is TLS section flags plus relocation modifier semantics; risk is inconsistent TLS typing between defined and undefined symbols.
