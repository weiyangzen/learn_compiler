# Research: sources/lttng-modules/include/wrapper/fs.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/fs.h`
Compatibility wrapper for `kernel_read()`. It preserves a stable `lttng_kernel_read(file, buf, count, pos)` signature while handling the older by-value-position kernel API.
Study note: the older branch manually advances `*pos` after a successful read, which callers rely on for uniform behavior. Low complexity, but ABI drift is the whole purpose.
