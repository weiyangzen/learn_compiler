# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrUtils.td

Source group: `group-006625-4f40bb393092`
Grouped report: `Docs/researches/groups/group-006625-4f40bb393092_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrUtils.td`
- Purpose: foundational utility layer for X86 TableGen instruction definitions. It provides prefix/encoding marker classes, type metadata, operand-string helpers, pseudo bases, and a large library of reusable instruction templates.
- Important symbols/config: prefix/encoding markers (`TB`, `T8`, `TA`, `VEX`, `EVEX`, `REX_W`, `PD/XS/XD/PS`), helper traits (`DefEFLAGS`, `UseEFLAGS`, `DisassembleOnly`, `NDD`, `NF`, `PL`), scalar type descriptors (`Xi8/Xi16/Xi32/Xi64`), vector type descriptors (`X86VectorVTInfo`), and generic templates (`I`, `Ii8`, `ITy`, `BinOp*`, `UnaryOp*`, `RI`, `PseudoI`, etc.).
- Dependencies: this file sits under almost every other `.td` in the subset. Visible users include shift/rotate, system, TBM, VMX, XOP, and vector compiler patterns.
- Integration role: it is the abstraction boundary that keeps individual instruction files declarative. `ITy` and the `BinOp*/UnaryOp*` families encode consistent asm-string construction, immediates, load/store flags, scheduling defaults, NDD behavior, and implicit REX/opcode tweaks from `X86TypeInfo`.
- Risks: this layer is highly leverage-heavy. A small change to `NDD`, `ITy`, operand-order string helpers, or shared templates can alter hundreds of generated instructions. The mixed responsibilities also make it easy to miss interactions between asm syntax, predicates, scheduling, and patterns.
- Study notes: this is the best starting point before reading any specialized X86 `.td` file. In particular, understand `X86TypeInfo`, `NDD`, and `ITy`; most later files are thin parameterizations of those abstractions.
