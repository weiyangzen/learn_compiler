# Research: sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.td

Source group: `group-006638-de478572a993`
Grouped report: `Docs/researches/groups/group-006638-de478572a993_research.md`

## `sources/llvm-project/llvm/lib/Target/Xtensa/XtensaInstrInfo.td`
- Main instruction-set specification in TableGen: ALU, shifts, loads/stores, branches, calls/returns, windowed ABI ops, boolean/fp/atomic/debug/exception/interrupt instructions, pseudos, and DSP include.
- Important symbols/config:
  - Core memory/control ops: `L32R`, `L8UI/L16SI/L16UI/L32I`, `S8I/S16I/S32I`, `J/JX`, `CALL0/CALLX0`, `RET`, `BR_JT`.
  - ABI/windowed ops: `ENTRY`, `CALL4/8/12`, `CALLX4/8/12`, `MOVSP`, `RETW`, `MOVSP_P`.
  - Custom-inserter pseudos: `SELECT`, `BRCC_FP`, `ATOMIC_CMP_SWAP_32_P`, load/store ops marked `usesCustomInserter = 1` for `MEMW`.
  - Feature gating is pervasive via `Requires<[...]>`.
- Dependencies: includes formats, operands, operators, and DSP definitions; uses many custom SD nodes from `XtensaOperators.td`.
- Integration role: source of generated opcode enums, matcher patterns, encoding/asm strings, and pseudo-op contracts used by lowering/custom inserters.
- Risks:
  - Many instructions rely on custom inserters or special lowering rather than direct patterns.
  - `BR_JT` is pseudo-only and later rewritten in asm printer.
  - Windowed and density variants coexist; selecting the wrong one is feature-sensitive.
- Study notes: use alongside `XtensaOperands.td` and `XtensaFeatures.td`; read the pseudo definitions because much backend behavior hangs off them, not just real opcodes.
