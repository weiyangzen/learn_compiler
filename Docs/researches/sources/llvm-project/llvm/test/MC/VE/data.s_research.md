# Research: sources/llvm-project/llvm/test/MC/VE/data.s

Source group: `group-006949-04ff1493ee7a`
Grouped report: `Docs/researches/groups/group-006949-04ff1493ee7a_research.md`

## `sources/llvm-project/llvm/test/MC/VE/data.s`
Positive data-directive test for VE assembly printing and emitted object bytes across `.2byte/.4byte/.8byte/.byte/.short/.word/.int/.long/.quad/.llong`. Dependencies are directive width semantics and endianness-sensitive object emission; role is confirming target-specific directive aliases and byte layout. Study note: object dump contents show VE’s little-endian emission clearly.
