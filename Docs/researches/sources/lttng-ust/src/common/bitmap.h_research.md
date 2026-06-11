# Research: sources/lttng-ust/src/common/bitmap.h

Source group: `group-007369-e6d70537fddf`
Grouped report: `Docs/researches/groups/group-007369-e6d70537fddf_research.md`

## `sources/lttng-ust/src/common/bitmap.h`
Purpose: tiny atomic bitmap API. It computes word/bit positions and uses userspace RCU atomics (`uatomic_or`, `uatomic_and`, `CMM_LOAD_SHARED`) for set/clear/test. Integration role is tracking per-counter overflow/underflow flags without locks. Risk: it assumes `unsigned long`-sized storage and uses `1U << bit`, so portability depends on `bit < CAA_BITS_PER_LONG`.
