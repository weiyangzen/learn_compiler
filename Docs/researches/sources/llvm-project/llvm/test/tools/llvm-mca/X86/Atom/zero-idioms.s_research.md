# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/zero-idioms.s

Source group: `group-007087-99fbc73654ce`
Grouped report: `Docs/researches/groups/group-007087-99fbc73654ce_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Atom/zero-idioms.s`
Atom-focused timeline and register-file test for self-operations often treated as zero idioms: `sub/xor` on GPRs, self `pcmpgt*`, `psub*`, `andn*`, `pandn`, and `pxor`. Integration role is to pin Atom’s behavior that these still decode to real 1-uOp instructions with ordinary port pressure and nonzero latency; risk: the name “zero-idioms” is architectural/semantic, not a promise of rename elimination on Atom, and the commented `pcmpgtq %mm2,%mm2` documents an ISA-invalid form.
