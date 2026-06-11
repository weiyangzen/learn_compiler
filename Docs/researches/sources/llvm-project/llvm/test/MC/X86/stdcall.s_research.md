# Research: sources/llvm-project/llvm/test/MC/X86/stdcall.s

Source group: `group-006984-f6ebcaf1ab97`
Grouped report: `Docs/researches/groups/group-006984-f6ebcaf1ab97_research.md`

## `sources/llvm-project/llvm/test/MC/X86/stdcall.s`
Purpose: verifies Windows stdcall-decorated symbol names such as `_mystdcall@8` survive in objects for both MSVC and GNU triples. Important symbols: `_mystdcall@8`, `foo`, and a matching `retl $8` callee. Integration role: symbol mangling/acceptance test in MC, not ABI behavior itself; risk is assembler sanitizing `@` or dropping decoration.
