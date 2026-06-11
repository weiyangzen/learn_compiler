# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/unknown-sew-is-err.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/unknown-sew-is-err.s`
- Purpose: negative validation test for invalid SEW token.
- Important symbols/config: `# LLVM-MCA-RISCV-SEW E99`; checks payload-specific failure text.
- Dependencies/integration: SEW parser validation and error reporting.
- Risks/study notes: mirrors LMUL negative test; together they define the user-facing contract for RISCV instrumentation comment syntax.
