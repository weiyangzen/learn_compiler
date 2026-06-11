# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrSGX.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrSGX.td`
- Purpose: minimal definition file for Intel SGX instructions.
- Important symbols/configuration:
  - Defines `ENCLS`, `ENCLU`, and `ENCLV`.
  - All are gated by `HasSGX`, use `WriteSystem`, and share `0F 01` encodings with different ModRM selectors.
- Dependencies: generic `I` instruction template, `TB` map/prefix encoding, predicate infrastructure.
- Integration role: provides encoding/scheduling metadata for assembler, disassembler, and any codegen path that references SGX opcodes.
- Risks:
  - No explicit patterns, implicit register contracts, or aliases are shown here, so semantics are mostly outside this file.
  - Because these are system instructions, side-effect modeling elsewhere is important even though the visible defs are sparse.
- Study notes: this file is intentionally thin; if behavior questions arise, the next place to look is intrinsic/lowering code rather than more TableGen structure here.
