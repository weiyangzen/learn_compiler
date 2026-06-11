# Research: sources/llvm-project/llvm/lib/Target/PowerPC/AsmParser/PPCAsmParser.cpp

Source group: `group-006544-180bf127c878`
Grouped report: `Docs/researches/groups/group-006544-180bf127c878_research.md`

## `sources/llvm-project/llvm/lib/Target/PowerPC/AsmParser/PPCAsmParser.cpp`
- Purpose: parses PowerPC assembly syntax into `MCInst`s, including operands, relocation specifiers, directives, TLS call forms, D-form memory syntax, and many extended mnemonics.
- Important symbols: `PPCAsmParser`, `PPCOperand`, `EvaluateCRExpr`, `extractSpecifier`, `parseOperand`, `processInstruction`, `matchAndEmitInstruction`, and auto-generated `PPCGenAsmMatcher.inc`.
- Dependencies: MC parser infrastructure, PowerPC target streamer and MC expr types, generated register/matcher tables, and `PPCInstrInfo` for memri validation.
- Integration: this is the main assembler frontend. It normalizes syntax, lowers aliases like `SUBI` to real opcodes, rewrites rotate/mask mnemonics, parses target directives (`.machine`, `.abiversion`, `.localentry`, `.gnu_attribute`), and emits target-streamer callbacks.
- Risks: `CreateTokenWithStringCopy` carries an in-code FIXME noting incorrect ownership/deallocation for overallocated token storage. Parser logic is heavily feature- and mode-dependent, especially around BookE `dcbt`, TLS forms, register spellings, and context immediates.
- Study notes: operand kinds deliberately blur immediates and symbolic expressions so the matcher can accept relocatable forms. `EvaluateCRExpr` supports symbolic CR aliases (`lt`, `eq`, `cr0`…`cr7`) plus simple add/mul expressions, which is specific and non-general by design.
