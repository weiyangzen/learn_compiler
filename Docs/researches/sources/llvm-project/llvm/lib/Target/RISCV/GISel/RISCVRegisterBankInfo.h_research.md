# Research: sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBankInfo.h

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/GISel/RISCVRegisterBankInfo.h`
- Purpose: declaration of the RISC-V register bank info class.
- Important symbols: `RISCVRegisterBankInfo` overrides `getInstrMapping` and `getRegBankFromRegClass`; helper methods define the FP-constraint inference policy.
- Dependencies: includes generated bank declarations from `RISCVGenRegisterBank.inc` and inherits `RegisterBankInfo`.
- Integration role: public interface used by instruction selection, legalizer constraints, and generic bank assignment.
- Risks: comments say `hasFPConstraints` returns true if MI “only uses and defines FPRs”, but implementation includes generic FP opcodes and some copy/use heuristics; readers need the `.cpp` for the real contract.
- Study notes: this header is small but accurately partitions the problem into mapping selection and FP-use inference.
