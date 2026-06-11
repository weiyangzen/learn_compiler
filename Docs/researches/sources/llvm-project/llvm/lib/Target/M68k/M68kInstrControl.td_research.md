# Research: sources/llvm-project/llvm/lib/Target/M68k/M68kInstrControl.td

Source group: `group-006526-2b570c5f78d1`
Grouped report: `Docs/researches/groups/group-006526-2b570c5f78d1_research.md`

## `sources/llvm-project/llvm/lib/Target/M68k/M68kInstrControl.td`
- Purpose: TableGen definitions for control flow and condition handling: `NOP`, `Scc`, jumps, conditional/unconditional branches, calls, tail-call pseudos, returns, carry-materialization pseudos, and trap/breakpoint instructions.
- Important symbols/configuration: `MxEncCondOp` maps M68k condition codes; `MxSccR/M` materialize boolean bytes from `CCR`; `MxBcc`/`MxBra`/`MxBsr` encode PC-relative branches with 8/16/32-bit displacement forms; `MxCall` covers `jsr`; `RET`/`TCRETURN*`/`TAILJMP*` model return and tail-call endpoints.
- Dependencies: consumes target DAG nodes like `MxBrCond`, `MxCall`, `MxRet`, and `MxSetCC_C`; depends on `CCR`, `SP`, predicate flags like `AtLeastM68020`, `IsPIC`, `IsNotPIC`, and addressing-mode operand classes.
- Integration role: this file is the machine target for the lowering file’s condition-code-centric branch/select model. `SETCC_C` pseudos are especially important for carry-bit materialization used by `LowerSETCCCARRY` and some select/branch optimizations.
- Risks: status comments still mark some control-flow features incomplete; there are FIXME comments around pseudo-vs-pattern implementation for `SETCS_C*`. Tail-call and PIC support are constrained, and branch-width selection depends on later relaxation/encoding choices.
- Study notes: use this with `TranslateM68kCC`, `EmitCmp`, `EmitTest`, and `EmitLoweredSelect` from the lowering file; together they explain how generic comparisons become CCR-producing ops plus `Bcc`/`Scc`/PHI diamonds.
