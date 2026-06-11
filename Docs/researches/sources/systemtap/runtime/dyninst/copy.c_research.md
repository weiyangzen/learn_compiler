# Research: sources/systemtap/runtime/dyninst/copy.c

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/dyninst/copy.c`
Implements self-process memory reads/writes via `process_vm_readv/writev` with `/proc/self/mem` fallback, plus string/user-copy helpers. It integrates generated dereference code with dyninst userspace targets; risks are kernel/glibc feature variability, `/proc/self/mem` write refusal on some systems, and partial-fault behavior around cross-page strings.
