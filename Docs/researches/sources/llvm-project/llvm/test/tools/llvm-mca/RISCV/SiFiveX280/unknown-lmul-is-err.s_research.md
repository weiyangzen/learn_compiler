# Research: sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/unknown-lmul-is-err.s

Source group: `group-007077-7e90e7ccafda`
Grouped report: `Docs/researches/groups/group-007077-7e90e7ccafda_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/RISCV/SiFiveX280/unknown-lmul-is-err.s`
- Purpose: negative validation test for invalid LMUL token.
- Important symbols/config: `# LLVM-MCA-RISCV-LMUL MF9`; checks failure text includes bad payload.
- Dependencies/integration: LMUL enum/parser validation.
- Risks/study notes: useful for guarding accepted-token set; if future RVV variants add new LMUL spellings, this test may need updating intentionally.
