# Research: sources/llvm-project/llvm/test/MC/Sparc/Misc/little-endian.s

Source group: `group-006943-74769fb4e9bb`
Grouped report: `Docs/researches/groups/group-006943-74769fb4e9bb_research.md`

## `sources/llvm-project/llvm/test/MC/Sparc/Misc/little-endian.s`
Purpose: ensure SPARC little-endian targets emit reversed instruction byte order and apply fixups to the correct byte lanes. It uses `call %g1` and `ba .BB0` under `sparcel-linux-gnu`; study note: this is a backend byte-order test, not an ISA semantic test.
