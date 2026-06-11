# Research: sources/perfetto/src/traced/probes/packages_list/packages_list_unittest.cc

Source group: `group-007551-20b46b6eb29b`
Grouped report: `Docs/researches/groups/group-007551-20b46b6eb29b_research.md`

## `sources/perfetto/src/traced/probes/packages_list/packages_list_unittest.cc`
Tests `ReadPackagesListLine` and `ParsePackagesListStream` for package parsing and exact/regex filtering. Important coverage: debuggable/profileable flags, `version_code`, empty exact-filter behavior, regex union semantics, and exact+regex combination; it uses `base::Pipe` plus `ScopedFstream` to emulate a stream without `fmemopen` for low Android API portability. Integration-wise this locks down `packages_list` parser/data-source behavior; risk/study note: only happy-path parsing/filtering is covered here, not malformed lines, regex compilation failures, or duplicate UID/package interactions.
