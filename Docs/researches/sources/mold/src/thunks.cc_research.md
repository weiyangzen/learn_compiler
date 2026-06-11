# Research: sources/mold/src/thunks.cc

Source group: `group-007381-db14264b5389`
Grouped report: `Docs/researches/groups/group-007381-db14264b5389_research.md`

## `sources/mold/src/thunks.cc`
Implements range-extension thunk generation for ARM32/ARM64/PPC targets where direct branch reach is limited. Key pieces are `requires_thunk`, `OutputSection<E>::create_range_extension_thunks`, `remove_redundant_thunks`, and `gather_thunk_addresses`; together they pessimistically place thunk groups, then prune them after final addresses are known, and finally index thunk addresses per symbol for relocation application. It integrates tightly with executable output section sizing and relocation semantics; risks are branch-range math, ISA-mode interworking (ARM/Thumb, PPC TOC/r2 handling), and the two-pass sizing dependency.
