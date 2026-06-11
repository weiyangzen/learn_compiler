# Research: sources/llvm-project/llvm/test/MC/RISCV/tail-call.s

Source group: `group-006941-7c6273a5c037`
Grouped report: `Docs/researches/groups/group-006941-7c6273a5c037_research.md`

## `sources/llvm-project/llvm/test/MC/RISCV/tail-call.s`
Purpose: checks `tail` pseudo expansion and relocations. Important symbols/config: `tail foo/bar/zero/f1/ra/foo@plt`, expected `R_RISCV_CALL_PLT`, and register choice change from `t1` to `t2` when `+experimental-zicfilp` is enabled. Dependencies/integration: covers pseudo expansion, relocation emission, symbol/register-name ambiguity, and extension-specific scratch-register policy; risk/study note: strong integration test.
