# Research: sources/lttng-modules/include/wrapper/mm.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/mm.h`
Memory-management compatibility helpers. It normalizes setting `vm_flags` and exposes `wrapper_check_enough_free_pages()` using `si_mem_available()` when possible, otherwise returning `true`.
Important symbols are `wrapper_vm_flags_set` and `wrapper_check_enough_free_pages`. Risk is conservative behavior on old kernels: the fallback cannot actually verify memory pressure.
