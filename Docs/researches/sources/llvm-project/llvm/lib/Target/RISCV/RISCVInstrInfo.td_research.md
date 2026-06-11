# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfo.td

Source group: `group-006567-4a930e0c6982`
Grouped report: `Docs/researches/groups/group-006567-4a930e0c6982_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfo.td`

Core RISC-V TableGen hub for the backend. It defines target-specific SelectionDAG nodes (`RVSDNode`, call/return/CSR/address/TLS/probing nodes), operand classes/immediate validators, base instruction templates, the RV32I/RV64I instruction set, assembler pseudos/aliases, `.insn` directive forms, and a large set of SelectionDAG/GlobalISel patterns.

Important symbols/configuration:
- `RVSDNode` adds target-specific `TSFlags` bits for passthru/mask operands.
- Custom DAG nodes cover calls (`riscv_call`, `riscv_tail`), returns, `riscv_selectcc`, `riscv_brcc`, CSR access nodes, address materialization (`riscv_hi`, `riscv_add_lo`, `riscv_lla`), stack probing, pair packing/splitting, and guarded indirect control flow.
- Operand machinery is extensive: `RISCVUImmOp`, `RISCVSImmOp`, specialized immediates like `simm12_lo`, `bare_simm13_lsb0`, `simm21_lsb0_jal`, `csr_sysreg`, `uimmlog2xlen`, and parser-only symbol operands for calls/TLS/pseudo jumps.
- Base instruction templates (`Load_ri`, `Store_rri`, `ALU_ri`, `ALU_rr`, `CSR_ir`, `Priv`, etc.) centralize opcode forms, side-effect flags, and scheduling classes.

Dependencies/integration:
- Includes all major sub-target files: formats, M/A/F/D/Q/Z* extensions, compressed/vendor extensions, and `RISCVInstrGISel.td`.
- Pattern definitions here are the common substrate used by extension files (`LdPat`, `StPat`, `SelectCC_GPR_rrirr`, shift-mask helpers, W-op predicates, etc.).
- Many parser/decoder hooks are external C++ methods referenced by name (`parseFenceArg`, `decodeUImmOperand`, `selectAddrRegImm`, `renderFrameIndex`, etc.).

Risks:
- This file is the central ABI/encoding contract for base instructions and assembly syntax; small predicate or operand changes can affect parsing, printing, compression eligibility, relaxations, and instruction selection simultaneously.
- Several pseudos intentionally model multi-instruction sequences with approximate `Size`/`Sched`; backend changes must remember later expansion phases.
- Many patterns depend on subtle semantic helpers (`HasOneUse`, `hasAllWUsers`, `orDisjoint`, sign/zero extension facts). Reordering or broadening patterns can cause missed compression or wrong-code in RV64 W-forms.

Study notes:
- Read this file as three layers: operand/type system, concrete instruction definitions, then legalization/selection patterns.
- The base load/store/arithmetic templates and `Pat*` helpers are reused heavily by extension files; understanding them pays off across the target.
- The split between parser-visible pseudos (`PseudoCALL`, `PseudoTAIL`, `PseudoLLA`, `.insn` aliases) and codegen-only pseudos is especially important for assembler/disassembler behavior.
