# Research: sources/systemtap/runtime/linux/compat_unistd.h

Source group: `group-007656-e7595c318bd7`
Grouped report: `Docs/researches/groups/group-007656-e7595c318bd7_research.md`

## `sources/systemtap/runtime/linux/compat_unistd.h`
Purpose: enormous syscall-number compatibility shim across kernels and architectures. Key symbols/deps: default `__NR_*` definitions to sentinel `__NR_syscall_max + 1`, large `__NR_ia32_*` table for `__x86_64__`, and `__NR_compat_*` mappings for x86_64, ppc64, s390x, aarch64, plus ia64 special case. Integration/risk/study: enables generated/runtime code to reference syscall numbers uniformly; main risk is silent “missing syscall” behavior via sentinel values and architecture/version-specific exceptions.
