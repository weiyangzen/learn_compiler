# Research: sources/lttng-ust/src/common/bitfield.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/bitfield.h`
Purpose: endian-aware, signedness-safe bitfield read/write macros. It implements masking, safe shifts, and `bt_bitfield_{read,write}_{le,be}` using `__typeof__`, two’s-complement assumptions, and `lttng/ust-endian.h`. Integration role is binary layout/serialization support, likely for trace payload packing. Risks: macro-heavy code has strict preconditions on shift ranges and type sizes; correctness depends on native/compiler integer semantics that are asserted but still subtle.
