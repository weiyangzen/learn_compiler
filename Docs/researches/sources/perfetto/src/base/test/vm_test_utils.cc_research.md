# Research: sources/perfetto/src/base/test/vm_test_utils.cc

Source group: `group-007485-54b45958ec22`
Grouped report: `Docs/researches/groups/group-007485-54b45958ec22_research.md`

## `sources/perfetto/src/base/test/vm_test_utils.cc`
Implements `vm_test_utils::IsMapped`, a platform-specific check for whether pages in a range are resident/mapped, using working-set APIs on Windows and `mincore` on POSIX variants. Dependencies include OS VM headers, page-size helpers, and logging. Risks/study notes: semantics are “currently mapped into process working set,” not merely addressable memory; platform branches differ materially, especially for Fuchsia/NaCl where the function returns `true` unconditionally.
