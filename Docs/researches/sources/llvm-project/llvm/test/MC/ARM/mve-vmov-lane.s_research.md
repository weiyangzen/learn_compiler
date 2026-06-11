# Research: sources/llvm-project/llvm/test/MC/ARM/mve-vmov-lane.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-vmov-lane.s`
Purpose: documents the v8.1-M extension that allows `Q`-register lane syntax for `vmov.32` lane moves, while still accepting legacy `D` syntax for portability from v8.0-M. Dependencies/integration: it compares `thumbv8m.main` against `thumbv8.1m.main` to pin the architecture gate, so the key study note is that acceptance here is a deliberate assembler extension, not strict spec-only behavior.
