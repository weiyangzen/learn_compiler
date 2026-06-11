# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA3Info.h

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrFMA3Info.h`
- Purpose: declares the FMA3 grouping data structure and the public lookup API.
- Important symbols/config: `struct X86InstrFMA3Group` stores `Opcodes[3]`, `Attributes`, form indices (`Form132`, `Form213`, `Form231`), and attribute bits `Intrinsic`, `KMergeMasked`, `KZeroMasked`.
- Dependencies: only depends on `<cstdint>` here; the semantic dependency is on callers passing real x86 opcode numbers and TSFlags.
- Integration role: provides a compact abstraction for “these three opcodes are the same FMA operation in different operand-order forms,” which supports commuting and related transforms.
- Risks: attribute semantics are bitfield-based and additive; misuse could blur intrinsic vs masked distinctions. `operator<` sorts only by `Opcodes[0]`, so table construction must ensure that is the intended key.
- Study notes: this header is small but worth pairing directly with the `.cpp` macros, because the attribute bits and ordering assumptions are only fully clear when both are read together.
