# Research: sources/perfetto/src/kallsyms/lazy_kernel_symbolizer_unittest.cc

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kallsyms/lazy_kernel_symbolizer_unittest.cc`
Purpose: tests only the address-visibility heuristic used before parsing kallsyms. It distinguishes restricted all-zero files from readable ones with later nonzero addresses.

Important coverage: `CanReadKernelSymbolAddresses` with two temp-file fixtures `kRestrictedKallsyms` and `kUnrestrictedKallsyms`. Integration role: validates the policy gate for whether `kptr_restrict` lowering is needed. Study note: the unrestricted fixture starts with several zero-address lines, matching the implementation comment that first-line-only checks are insufficient.
