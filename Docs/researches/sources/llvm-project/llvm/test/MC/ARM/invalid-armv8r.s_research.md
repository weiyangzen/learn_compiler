# Research: sources/llvm-project/llvm/test/MC/ARM/invalid-armv8r.s

Source group: `group-006906-f959a5f3b217`
Grouped report: `Docs/researches/groups/group-006906-f959a5f3b217_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/invalid-armv8r.s`
Purpose: verifies `smc` remains unavailable without TrustZone on `armv8r` Cortex-R52/R52+. Important configuration is `-mcpu=cortex-r52` and `cortex-r52plus`; single symbol is `smc #0xf`. Integration role is architecture/extension gating for secure monitor instructions.
