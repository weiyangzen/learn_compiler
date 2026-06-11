# Research: sources/llvm-project/llvm/test/MC/RISCV/insn_xqci-invalid.s

Source group: `group-006936-336761a217bf`
Grouped report: `Docs/researches/groups/group-006936-336761a217bf_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/insn_xqci-invalid.s`
Negative parser and range tests for custom `qc.*` `.insn` formats from the Xqci family. It covers opcode/funct range checks, register parsing, immediate widths, memory-operand syntax, and extra-operand rejection for `qc.eai/qc.ei/qc.eb/qc.ej/qc.es`; the integration role is custom-extension assembly support, with risk concentrated in exact grammar and immediate-bound enforcement.
