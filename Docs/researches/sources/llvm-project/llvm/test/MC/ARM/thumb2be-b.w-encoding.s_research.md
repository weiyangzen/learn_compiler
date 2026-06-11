# Research: sources/llvm-project/llvm/test/MC/ARM/thumb2be-b.w-encoding.s

Source group: `group-006910-b747c5ce598d`
Grouped report: `Docs/researches/groups/group-006910-b747c5ce598d_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/thumb2be-b.w-encoding.s`
Purpose: checks endian-sensitive byte layout for `b.w` fixups under little-endian `thumbv7` and big-endian `thumbebv7`. Important artifact is the same `fixup_t2_uncondbranch` with different emitted byte order. Study note: this is binary-tooling relevant because fixup placement must match endianness.
