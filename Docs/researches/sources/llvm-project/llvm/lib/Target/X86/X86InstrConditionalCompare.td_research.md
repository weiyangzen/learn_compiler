# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrConditionalCompare.td

Source group: `group-006622-2de9527bb29f`
Grouped report: `Docs/researches/groups/group-006622-2de9527bb29f_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrConditionalCompare.td`
- Purpose: defines x86 conditional compare/test instructions `ccmp` and `ctest` as TableGen records, including reg/reg, reg/imm, reg/mem, and mem/reg forms.
- Important symbols/config: `BinCondOp` is the core template. It marks ops `isCodeGenOnly`, `ForceDisassemble`, `Uses/Defs = [EFLAGS]`, `hasTwoConditionalOps = 1`, EVEX encoding, `T_MAP4`, and `Requires<[In64BitMode]>`. `ImmT` is derived from operand type with nested `!if`.
- Dependencies: uses `Format`, `X86TypeInfo`, register/memory operand classes, `SchedRW` classes, and the `X86ccmp`/`X86ctest` DAG nodes and `X86ctestpat` fragment defined elsewhere.
- Integration role: bridges SelectionDAG nodes to concrete machine instructions via `Pat` rules; the `_REV`/memory variants expose exact encodings even when some are primarily for disassembly/codegen plumbing.
- Risks: conditional operands are extra hidden semantics beyond ordinary compare/test; immediate-width selection is easy to break; `ctest` patterns rely on the duplicated-`and` fragment `X86ctestpat`, so matching behavior is less obvious than plain compares.
- Study notes: start with `BinCondOp`, then scan the `CCMP*`/`CTEST*` defs, then the bottom `Pat` rules to see which forms are actually selected.
