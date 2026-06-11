# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrAtomics.td

Source group: `group-006605-f55c1d26ea01`
Grouped report: `Docs/researches/groups/group-006605-f55c1d26ea01_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblyInstrAtomics.td`
- Purpose: TableGen definitions for atomic instructions and selection patterns: wait/notify, fences, atomic loads/stores, binary RMWs, and cmpxchg-style ternary RMWs for both 32-bit and 64-bit addressing modes.
- Important symbols/configuration:
  - `AtomicAddrOps32` / `AtomicAddrOps64` are `ComplexPattern`s backed by `SelectAtomicAddrOperands32/64`, producing `{offset, addr, order}`-style operands.
  - `ATOMIC_I` and `ATOMIC_NRI` multiclasses factor common encoding/opcode-prefix logic (`0xfe00 | lowbyte`) and `HasAtomics` gating.
  - Defines full opcode families:
    - `MEMORY_ATOMIC_NOTIFY_*`, `MEMORY_ATOMIC_WAIT*_*`
    - `COMPILER_FENCE`, `ATOMIC_FENCE`
    - `ATOMIC_LOAD*`, `ATOMIC_STORE*`
    - `ATOMIC_RMW_*` for add/sub/and/or/xor/xchg/cmpxchg with subword `_U_` variants
  - Pattern fragments encode legalized DAG shapes for zero-/sign-extension and truncation cases, especially where LLVM legalizer rewrites 64-bit subword atomics into `trunc`, `zext`, `anyext`, `assertzext`, etc.
- Dependencies/integration:
  - Consumes SelectionDAG atomic nodes/pattern fragments and relies on C++ selector helpers for address+order extraction.
  - Feature-gated by `HasAtomics`, plus address-width predicates `HasAddr32` / `HasAddr64`.
- Risks:
  - Pattern coverage is subtle because atomic legalizer output differs from non-atomic loads/stores; mismatches here can silently miss instruction selection opportunities.
  - Memory order and alignment operands are always explicit, so assembler/disassembler and selector contracts must stay aligned.
- Study notes:
  - Sign-extending atomic loads/RMWs are generally synthesized as zero-extending atomic ops followed by separate sign-extension instructions.
  - `COMPILER_FENCE` is a pseudo with `Defs = [ARGUMENTS]`, used only to block reordering.
