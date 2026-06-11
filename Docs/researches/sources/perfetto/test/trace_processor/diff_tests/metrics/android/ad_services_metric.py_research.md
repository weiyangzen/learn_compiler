# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/android/ad_services_metric.py

Source group: `group-007562-0b58fddd8cb4`
Grouped report: `Docs/researches/groups/group-007562-0b58fddd8cb4_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/android/ad_services_metric.py`
- Purpose: synthetic trace for the `ad_services_metric` metric, modeling latency slices for consent manager, ad ID/app set ID, and ODP operations.
- Important symbols/configuration: named constants like `CONSENT_MANAGER_INITIALIZATION_EVENT`, `AD_ID_CACHE_EVENT`, `ODP_MANAGER_EXECUTE_EVENT`; emits syscalls plus atrace begin/end slices on tids `42`/`43`.
- Dependencies/integration: uses `synth_common` atrace helpers and is consumed by `AndroidMetrics.test_ad_services_metric`.
- Risks/study notes: event names are the contract; metric behavior depends on these exact strings and durations encoded in nanoseconds.
