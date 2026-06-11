# Research: sources/perfetto/src/trace_processor/metrics/sql/android/android_package_list.sql

Source group: `group-007519-e35bac007490`
Grouped report: `Docs/researches/groups/group-007519-e35bac007490_research.md`

## `sources/perfetto/src/trace_processor/metrics/sql/android/android_package_list.sql`
This is a thin serializer from `package_list` into `AndroidPackageList`. The only symbol is `android_package_list_output`, which wraps each row into `AndroidPackageList_Package(package_name, uid, version_code)` and emits a repeated `packages` field. Integration is straightforward metadata export; study note: there is no filtering, deduplication, or ordering here, so source-table quality directly determines output.
