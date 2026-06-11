# Research: sources/lttng-modules/include/wrapper/compiler.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/compiler.h`
Compiler and kernel-API compatibility helpers. It rejects known bad GCC versions for ARM/AArch64, backfills `READ_ONCE`/`WRITE_ONCE`, defines `LTTNG_READ_ONCE` with pre-4.15 dependency ordering, provides `__LTTNG_COMPOUND_LITERAL`, and backfills `static_assert`.
This header is foundational for many other wrappers and macro-generated structures. Study note: the custom compound literal macro is heavily used by `events.h` static metadata builders.
