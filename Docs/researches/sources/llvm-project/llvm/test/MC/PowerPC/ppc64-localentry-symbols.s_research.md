# Research: sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry-symbols.s

Source group: `group-006933-e0d7bb5091e2`
Grouped report: `Docs/researches/groups/group-006933-e0d7bb5091e2_research.md`

## `sources/llvm-project/llvm/test/MC/PowerPC/ppc64-localentry-symbols.s`
Purpose: validates that `.localentry` metadata survives through symbol typing, weak aliases, `.symver`, `.set`, and FreeBSD-flavored symbol presentation. Important symbols are `foo`, `__impl_foo`, `func`, `weak_func`, and `err`; `.abiversion 2` is required context because localentry is ELFv2-specific. Integration role: checks symbol table `Other` bits (`0x60`) rather than relocations or code bytes. Risk/study note: this is mostly a symbol semantics test; the PR44284 tail guards against a historical crash when a `.set` target is later redefined.
