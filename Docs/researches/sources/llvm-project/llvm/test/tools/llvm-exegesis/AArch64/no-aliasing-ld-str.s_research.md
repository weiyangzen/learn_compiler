# Research: sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/no-aliasing-ld-str.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-exegesis/AArch64/no-aliasing-ld-str.s`
Purpose: ensures printed disassembly does not alias generated instructions to misleading `ld*`/`st*` mnemonics. Important bits: dump object to disk for `FMOVWSr`, disassemble with `llvm-objdump`, then `CHECK-NOT` on `ld[1-4]`/`st[1-4]`. Dependencies/integration: tests assembly/disassembly naming stability rather than benchmark values. Risks/study notes: disabled for unstable snippet-generation failures.
