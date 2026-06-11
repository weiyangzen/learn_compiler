# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVBaseInfo.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVBaseInfo.h`
Central MC/back-end vocabulary header for RISC-V. It defines operand kind enums (`RISCVOp::OperandType`), instruction TSFlags layout/helpers in `RISCVII` (format, VL/SEW/policy/tied-pseudo/rounding/XSfmm bits), machine operand target flags (`MO_*`), fence/rounding/exception enums, CSR/sysreg metadata, ABI and feature parsing hooks, compressed/uncompressed helpers, Zc register-list encoding, vector pseudo lookup tables, and several generated searchable tables from `RISCVGenSearchableTables.inc`. Main dependencies are `MCInstrDesc`, `FeatureBitset`, `RISCVISAInfo`, generated register/opcode tables, and `RISCVMCTargetDesc.h`; integration-wise, this header is the glue shared by asm parsing/printing, code emission, ELF/Mach-O relocation code, and vector-pseudo lowering. Main risks are bitfield drift against TableGen (`RISCVInstrFormats.td` must stay synchronized), heavy reliance on operand ordering assertions (`getVLOpNum`, `getSEWOpNum`, XSfmm helpers), and feature-sensitive behavior such as `getTailExpandUseRegNo` or sysreg availability checks.
