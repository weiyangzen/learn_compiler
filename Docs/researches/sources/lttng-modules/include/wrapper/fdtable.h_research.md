# Research: sources/lttng-modules/include/wrapper/fdtable.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/fdtable.h`
Compatibility wrapper around fd lookup and close-on-exec queries. It selects different implementations of `lttng_lookup_fdget_rcu()` and `lttng_close_on_exec()` based on kernel version.
Important details are the migration from `fcheck`/`lookup_fd_rcu` to `lookup_fdget_rcu` and finally `fget_raw` on 6.13+, plus the `files_fdtable()` difference before 6.10. Risks are file lifetime/refcount correctness and subtle API semantic changes across versions.
