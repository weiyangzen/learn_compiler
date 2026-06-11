# Research: sources/perfetto/src/trace_redaction/prune_package_list_integrationtest.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/prune_package_list_integrationtest.cc`
- Purpose: integration tests package-list pruning on real traces, including shared-uid cases across multiple package names and duplicated package lists.
- Important symbols: `GetPackageInfo`, `GetPackageNames`, tests for single package retention and all shared-uid instances.
- Dependencies: `FindPackageUid`, `PrunePackageList`, integration fixture, pbzero/gen package protos.
- Integration role: validates that uid-based pruning aligns with real Android package-list duplication patterns.
- Risks/study notes: intentionally retains all names sharing a uid because later redaction logic only has uid-level attribution.
