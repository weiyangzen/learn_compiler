# Research: sources/perfetto/src/kernel_utils/BUILD.gn

Source group: `group-007487-0b6f7b3d61aa`
Grouped report: `Docs/researches/groups/group-007487-0b6f7b3d61aa_research.md`

## `sources/perfetto/src/kernel_utils/BUILD.gn`
Purpose: GN build file for kernel utility helpers. It currently exposes a syscall table library, a wakelock-error constants header-only target, and unit tests.

Important configuration: `source_set("syscall_table")` includes generated header; `source_set("kernel_wakelock_errors")` is header-only; `perfetto_unittest_source_set("unittests")` covers syscall table tests. Integration role: build packaging for kernel metadata helpers used elsewhere in Perfetto. Study note: `kernel_wakelock_errors` having no deps/sources beyond the header signals pure constant use.
