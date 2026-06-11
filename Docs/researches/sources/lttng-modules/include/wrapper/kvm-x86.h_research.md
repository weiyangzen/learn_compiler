# Research: sources/lttng-modules/include/wrapper/kvm-x86.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/wrapper/kvm-x86.h`
Optional x86 KVM wrapper for extracting exit information and segment bases through `kvm_x86_ops` on newer kernels. It relies on `CONFIG_KALLSYMS_ALL` and lazy symbol lookup.
Important symbols are `lttng_kvm_x86_get_exit_info`, `lttng_kvm_x86_get_segment_base`, and the compile-time canary for `kvm_x86_ops`. Risks are runtime symbol absence and global static caching of the looked-up ops pointer.
