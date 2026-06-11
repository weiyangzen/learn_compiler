# Research: sources/systemtap/runtime/linux/access_process_vm.h

Source group: `group-007655-2b2b3ff72aff`
Grouped report: `Docs/researches/groups/group-007655-2b2b3ff72aff_research.md`

## `sources/systemtap/runtime/linux/access_process_vm.h`
Provides a local implementation of kernel `access_process_vm`-style helpers using `get_user_pages*`, `kmap`, and page copy helpers, with and without cache flushing. It integrates remote task memory access where kernels do not export the helper. Risks are extensive kernel-API signature churn, page-pin semantics, and architecture/cache correctness.
