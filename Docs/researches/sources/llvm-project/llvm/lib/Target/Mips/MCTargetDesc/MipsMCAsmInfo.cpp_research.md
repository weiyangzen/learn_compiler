# Research: sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCAsmInfo.cpp

Source group: `group-006529-d6b735219a11`
Grouped report: `Docs/researches/groups/group-006529-d6b735219a11_research.md`

## `sources/llvm-project/llvm/lib/Target/Mips/MCTargetDesc/MipsMCAsmInfo.cpp`
- Implements target-specific asm-info behavior for ELF and COFF, plus MIPS specifier-expression printing/evaluation.
- Constructors set endianness, pointer/stack slot size, internal/private symbol prefixes by ABI, directives (`.2byte`, `.4byte`, `.8byte`, `.space`), exception model, and debug/CFI behavior.
- `printImpl()` renders MIPS relocation specifiers like `%hi`, `%lo`, `%got_page`, `%call16`, `%pcrel_hi`, etc. `evaluate()` converts `MCSpecifierExpr` into `MCValue` specifiers and has a special case for `%hi/%lo(%neg(%gp_rel(X)))`.
- `Mips::createGpOff()` constructs the nested expression form used for GP-offset lowering; `isGpOff()` pattern-matches it back.
- Integration role: this is the textual and semantic bridge between assembler syntax and relocation-bearing `MCExpr` trees.
- Risks: specifier evaluation rejects subexpressions with `SubSym`; some expression shapes are intentionally unsupported. The special GP-offset nesting is subtle and shared with emitter/backend logic.
- Study note: good file for tracing how `%foo(sym)` syntax becomes fixups.
