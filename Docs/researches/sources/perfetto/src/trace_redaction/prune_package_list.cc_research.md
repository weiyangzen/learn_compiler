# Research: sources/perfetto/src/trace_redaction/prune_package_list.cc

Source group: `group-007543-ec5f98e9b7fa`
Grouped report: `Docs/researches/groups/group-007543-ec5f98e9b7fa_research.md`

## `sources/perfetto/src/trace_redaction/prune_package_list.cc`
- Purpose: rewrites `packages_list` so only entries matching the target normalized uid remain.
- Important symbols: `PrunePackageList::Transform`, `OnPackageList`.
- Dependencies: `Context.package_uid`, `NormalizeUid`, `proto_util`, `PackagesList` pbzero.
- Integration role: reduces obvious package metadata leakage while retaining all duplicate entries sharing the selected uid.
- Risks/study notes: packet is preserved even if package list becomes sparse; implementation first probes for the field and otherwise no-ops; unused `trace_packet_decoder` local suggests leftover code.
