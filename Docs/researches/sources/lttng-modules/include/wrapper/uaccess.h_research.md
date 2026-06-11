# Research: sources/lttng-modules/include/wrapper/uaccess.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/uaccess.h`
User-access compatibility wrapper. It normalizes `access_ok` calling convention, backfills `copy_struct_from_user` on older kernels, and supplies `lttng_check_zeroed_user()` plus aligned-byte-mask logic via `wrapper/bitops.h`.
Important symbols are `lttng_access_ok`, `lttng_copy_struct_from_user`, and the older-kernel `lttng_check_zeroed_user` implementation. Risks are subtle ABI-validation behavior differences across kernels and the need to correctly reject oversized non-zero trailing user structs.
