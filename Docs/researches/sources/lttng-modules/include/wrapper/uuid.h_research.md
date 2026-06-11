# Research: sources/lttng-modules/include/wrapper/uuid.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/uuid.h`
UUID/GUID compatibility wrapper. It normalizes GUID generation across the switch from `uuid_le_gen` to `guid_gen` and aliases `guid_t` on older kernels.
Important symbol is `lttng_guid_gen`. This is a small portability shim with low local complexity.
