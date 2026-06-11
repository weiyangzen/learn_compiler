# Research: sources/lttng-ust/src/lib/lttng-ust-fork/ustfork.c

Source group: `group-007372-9dc2fa511dbc`
Grouped report: `Docs/researches/groups/group-007372-9dc2fa511dbc_research.md`

## `sources/lttng-ust/src/lib/lttng-ust-fork/ustfork.c`
Wraps `fork`, `daemon`, Linux `clone/setns/unshare/setres*`, FreeBSD `rfork`, and various uid/gid setters, forwarding to libc but surrounding state-changing calls with `lttng_ust_before_fork/after_*` hooks. Important design points are lazy multi-thread-safe `dlsym` initialization, `LAZY_INITIALIZE_OR_NOSYS`, and the special `clone_fn` child trampoline for non-`CLONE_VM` clones. Risks: behavior is OS-conditional, some missing libc symbols only log and degrade, and correctness depends on those external `lttng_ust_after_*` hooks staying aligned with every wrapped syscall family.
