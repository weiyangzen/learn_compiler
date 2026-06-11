# Research: sources/perfetto/protos/perfetto/metrics/android/android_boot_unagg.proto

Source group: `group-007473-5d893d56424b`
Grouped report: `Docs/researches/groups/group-007473-5d893d56424b_research.md`

## `sources/perfetto/protos/perfetto/metrics/android/android_boot_unagg.proto`
Small container for post-boot unaggregated outputs, importing `app_process_starts_metric.proto` and `android_garbage_collection_unagg_metric.proto`. It ties together two lower-level metrics rather than defining new scalar fields. Integration role is a convenience envelope for boot investigations.
