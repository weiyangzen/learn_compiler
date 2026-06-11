# Research: sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.td

Source group: `group-006588-d613f749fc85`
Grouped report: `Docs/researches/groups/group-006588-d613f749fc85_research.md`

## `sources/llvm-project/llvm/lib/Target/Sparc/SparcInstrInfo.td`
Purpose: main SPARC TableGen instruction description. It defines feature predicates, operand/parser/decoder plumbing, SelectionDAG node types, reusable multiclasses for load/store/ALU families, concrete V8/V9/VIS/TLS/tail-call/atomic/FP instructions, and non-instruction lowering patterns.

Important symbols/configuration: `Is32Bit`/`Is64Bit`/`HasV9`/`HasVIS*`/`HasUA2005`/`HasOSA2011` gate emission and asm acceptance; `sparc_ptr_rc` and `ptr_op` switch pointer register class by hwmode; `simm13Op`, `MEMrr`, `MEMri`, branch/call targets, ASI/Membar/Prefetch tags define operand encoding/parsing; `SPcmp*`, `SPbr*`, `SPselect*`, `call`, `tailcall`, `tls*`, `load_gdop` are target DAG nodes. Reusable multiclasses like `F3_12`, `Load`, `Store`, `LoadASI`, `StoreASI` keep instruction families consistent.

Dependencies/integration: depends on `SparcInstrFormats.td` and included extensions `SparcInstr64Bit.td`, `SparcInstrVIS.td`, `SparcInstrUAOSA.td`, `SparcInstrCrypto.td`, `SparcInstrAliases.td`. Parser/encoder/decoder hooks named here must exist in C++ asm parser / disassembler / code emitter. Subtarget predicates map directly to `SparcSubtarget` getters.

Risks: dense predicate layering means feature mismatches can silently expose wrong mnemonics or patterns; many asm-only instructions (`LoadASI`, `StoreASI`, CASA variants, SMAC/UMAC comments) are not fully hooked to generic lowering; atomic fence lowering differs sharply between V8 and V9; frame/imm materialization patterns assume exact `HI22/LO10/HIX22/LOX10` semantics. Delayed-slot, compare glue, and pseudo custom inserters are easy places for backend regressions.

Study notes: read top-to-bottom as backend contract layers: predicates and operands first, then DAG node vocabulary, then multiclass templates, then concrete instructions, then fallback lowering patterns. Pay attention to comments around errata (`FSQRTS`, `FDIVS`), V8/V9 split, TLS, and atomics; they explain why some patterns are intentionally indirect.
