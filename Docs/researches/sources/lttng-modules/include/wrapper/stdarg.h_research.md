# Research: sources/lttng-modules/include/wrapper/stdarg.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/stdarg.h`
Simple include shim choosing `linux/stdarg.h` on newer kernels and plain `stdarg.h` otherwise. It exists to keep variadic code building across kernel header changes.
Low complexity, purely build compatibility.
