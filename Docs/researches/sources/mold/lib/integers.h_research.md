# Research: sources/mold/lib/integers.h

Source group: `group-007377-dae9a9663905`
Grouped report: `Docs/researches/groups/group-007377-dae9a9663905_research.md`

## `sources/mold/lib/integers.h`
- Purpose: endian-aware, unaligned-safe integer wrapper types for reading/writing binary file structures portably.
- Important symbols: template `Integer<T,is_le,size>`, aliases like `ul16`, `ub32`, `ul24`, signed/unsigned fixed-width aliases, helpers for native-endian detection and byte swap.
- Dependencies/integration: foundational ABI/binary tooling layer used throughout mold for ELF structures and serialized data.
- Risks/study notes: 24-bit special case is handled manually; code assumes compile-time byte-order macros are available or derives them from `__BYTE_ORDER__`; correctness here is critical to cross-linking and archive alignment safety.
