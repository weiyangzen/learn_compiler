# Research: sources/llvm-project/llvm/test/tools/llvm-ml/hexfloat_error.asm

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ml/hexfloat_error.asm`
Purpose: tests `/WX` promotion of hex-float sign warning to error. Important symbols/configuration: `REAL4 -3fa66666r` should fail with “MASM-style hex floats ignore explicit sign”. Dependencies/integration: warning classification and command-line warning-as-error handling. Risks/study notes: semantic point is that sign is discarded, not interpreted.
