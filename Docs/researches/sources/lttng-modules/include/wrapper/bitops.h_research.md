# Research: sources/lttng-modules/include/wrapper/bitops.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/bitops.h`
Compatibility wrapper for bitops details needed on older kernels. For kernels before 5.4 it adds `lttng_aligned_byte_mask(n)`, with endian-specific definitions.
This is a supporting header mainly consumed by user-access compatibility code. Risk is low but endian-sensitive.
