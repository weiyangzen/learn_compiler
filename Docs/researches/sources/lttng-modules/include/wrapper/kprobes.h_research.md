# Research: sources/lttng-modules/include/wrapper/kprobes.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/kprobes.h`
Thin kprobe/kretprobe compatibility wrapper. It normalizes access to the parent `kretprobe` and the recorded return address across kernel versions.
Symbols are `lttng_get_kretprobe` and `lttng_get_kretprobe_retaddr`. This is a focused ABI-stability shim with low local complexity.
