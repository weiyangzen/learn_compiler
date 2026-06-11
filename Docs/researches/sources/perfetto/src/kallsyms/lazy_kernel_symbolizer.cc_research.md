# Research: sources/perfetto/src/kallsyms/lazy_kernel_symbolizer.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/lazy_kernel_symbolizer.cc`
Purpose: lazily provisions and destroys a shared `KernelSymbolMap`, handling the privileged/readability concerns around `/proc/kallsyms`. It separates I/O/policy from the parser.

Important symbols/flows: `ParseInheritedAndroidKallsyms` uses inherited Android fd `ANDROID_FILE__proc_kallsyms` and `flock` on a separately opened `/proc/kallsyms` to serialize seqfile access; `ScopedKptrUnrestrict` temporarily lowers `/proc/sys/kernel/kptr_restrict` until addresses become visible; `GetOrCreateKernelSymbolMap` first tries inherited Android fd, else direct open under temporary unrestriction; `CanReadKernelSymbolAddresses` scans the first page for any nonzero address.

Dependencies: file utils, `KernelSymbolMap`, `flock`, `unistd`, thread checker. Integration role: shared symbolizer owner likely used by ftrace components. Risks/study notes: sysctl mutation is privileged and global to the system while in scope; `WriteKptrRestrict` does not verify full write length; inherited-fd logic assumes Android init cooperation and seqfile behavior described in comments.
