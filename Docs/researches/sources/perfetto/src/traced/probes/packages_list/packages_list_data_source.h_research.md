# Research: sources/perfetto/src/traced/probes/packages_list/packages_list_data_source.h

Source group: `group-007550-cc9e68ace9a1`
Grouped report: `Docs/researches/groups/group-007550-cc9e68ace9a1_research.md`

## `sources/perfetto/src/traced/probes/packages_list/packages_list_data_source.h`
Purpose: declares the packages-list datasource, package-stream parser entry point, and incremental-state management. It stores filters, parsed packages keyed by UID, seen UIDs, poller, task runner, writer, and parse/read error flags.

Integration role: combines static package metadata with runtime CPU-per-UID evidence to reduce trace volume. Study note: `GetWeakPtr()` is declared but not defined or used in the visible `.cc`; scheduling instead directly uses `weak_factory_.GetWeakPtr()`.
