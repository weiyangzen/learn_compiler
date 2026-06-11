# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLVZInstrInfo.td

Source group: `group-006524-1b54ba144e7d`
Grouped report: `Docs/researches/groups/group-006524-1b54ba144e7d_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArchLVZInstrInfo.td`
Purpose: declares a small LVZ extension instruction set, apparently virtualization/control oriented.
Important symbols/configuration: `Predicates = [HasExtLVZ]`; `GCSRRD`, `GCSRWR`, `GCSRXCHG` are CSR-style ops with `uimm14` CSR numbers; `GTLBFLUSH` and `HVCL` are fixed encodings; whole block is marked `hasSideEffects = 1`.
Dependencies: uses generic format classes `FmtCSR`, `FmtCSRXCHG`, `FmtI32`, `MISC_I15`, and register classes `GPR`/`GPRNoR0R1`.
Integration role: enables parsing/encoding/selection exposure for LVZ control instructions while enforcing the architectural constraint that exchange ops cannot use `r0/r1` in `rj`.
Risks: because everything is side-effecting and non-memory, later passes must preserve ordering; the `GCSRXCHG` operand class restriction is ABI/encoding critical.
Study notes: this file is intentionally narrow; compare it with `LoongArchRegisterInfo.td` for why `GPRNoR0R1` exists.
