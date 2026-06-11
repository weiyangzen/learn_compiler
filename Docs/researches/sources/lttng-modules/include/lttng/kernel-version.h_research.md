# Research: sources/lttng-modules/include/lttng/kernel-version.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/lttng/kernel-version.h`
Compatibility layer for kernel and distro version checks. It normalizes upstream and vendor kernel version codes and adds range predicates for Ubuntu, Debian, RHEL, SLE, Fedora, and RT kernels.
The key configuration surface is `LTTNG_LINUX_MAJOR/MINOR/PATCH`, with overflow handling for patchlevels `>= 256` to avoid `KERNEL_VERSION()` truncation. Integration role is central: many wrapper headers branch on these macros. Study note: SLE range logic is more complex than the others because it combines base kernel bounds with vendor sub-version bounds.
