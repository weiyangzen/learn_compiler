# Research: sources/lttng-modules/include/wrapper/poll.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/poll.h`
Tiny wrapper that defines `poll_wait_set_exclusive(poll_table)` as a no-op. The comment explicitly notes the resulting thundering-herd possibility.
Integration role is compatibility with kernels/interfaces expecting that helper. Risk is intentional: no exclusivity means more wakeups under heavy reader contention.
