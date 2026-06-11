# Research: sources/llvm-project/llvm/test/MC/Mips/micromips-alias.s

Source group: `group-006922-b09a8554843b`
Grouped report: `Docs/researches/groups/group-006922-b09a8554843b_research.md`

## `sources/llvm-project/llvm/test/MC/Mips/micromips-alias.s`
- Purpose: object-file metadata test that aliases preserve the microMIPS symbol marking.
- Key config: emits object then checks symbols with `llvm-readobj --symbols`.
- Important symbols: function label `f`, object label `o`, aliases `bar = f` and `foo = o`, symbol `Other` field `0x80`.
- Integration role: validates ELF symbol annotation propagation through aliases, not instruction encoding.
- Risks/study notes: toggles `.set micromips` / `.set nomicromips` around definitions to prove the alias inherits the defining symbol’s ISA mode.
