# Research: sources/llvm-project/llvm/lib/Target/Sparc/AsmParser/SparcAsmParser.cpp

Source group: `group-006586-a156cefe5a27`
Grouped report: `Docs/researches/groups/group-006586-a156cefe5a27_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/AsmParser/SparcAsmParser.cpp`
- Purpose: target asm parser from SPARC textual assembly into `MCInst`, including operand parsing, mnemonic validation, pseudo expansion (`SET`, `SETSW`, `SETX`), ASI/prefetch/membar syntax, and TLS/GOT relocation forms.
- Important symbols: `SparcAsmParser`, `SparcOperand`, `matchAndEmitInstruction`, `parseOperand`, `parseMEMOperand`, `parseTailRelocSym`, `adjustPICRelocation`, `validateTargetOperandClass`. Large static register tables back custom register canonicalization and pair/double/quad morphing.
- Dependencies/integration: depends on generated matcher/writer tables from `SparcGenAsmMatcher.inc`, ELF relocation codes, `Sparc::parseSpecifier`, ASI/prefetch searchable tables, and the MC parser framework. Registered by `LLVMInitializeSparcAsmParser()` for `sparc`, `sparcv9`, and `sparcel`.
- Risks: parser behavior is tightly coupled to token sequencing and generated matcher expectations; memory/ASI parsing has special-case rewrites (`%asi` converting `[base+%g0]` to immediate-zero form); `parsePrefetchTag` validates 8-bit values while error text says `0..31`; custom `%rN` parsing uses `RegNo < 31`, so `r31` appears excluded; `parseMEMOperand`’s base-only path passes unset `S/E` locations.
- Study notes: this file is the main reference for accepted SPARC asm surface syntax. It also shows how PIC changes `%hi/%lo` into `%pc*` or `%got*`, and how unavailable mnemonics are rejected before operand parsing to improve diagnostics.
