# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/riscv-sew-instrument-no-data-is-err.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/riscv-sew-instrument-no-data-is-err.s`
- Purpose: negative parser test for missing SEW payload.
- Important symbols/config: malformed `# LLVM-MCA-RISCV-SEW`; checks “Failed to create RISCV-SEW instrument with no data”.
- Dependencies/integration: same error path machinery as LMUL negative test.
- Risks/study notes: small but important guard that SEW and LMUL use distinct validation paths/messages.
