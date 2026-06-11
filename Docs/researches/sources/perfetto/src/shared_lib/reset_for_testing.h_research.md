# Research: sources/perfetto/src/shared_lib/reset_for_testing.h

Source group: `group-007495-bbe045e4c488`
Grouped report: `Docs/researches/groups/group-007495-bbe045e4c488_research.md`

## `sources/perfetto/src/shared_lib/reset_for_testing.h`
Purpose: declarations for shared-library test-only reset/destruction hooks.

- Important symbols: `ResetDataSourceTls`, `ResetTrackEventTls`, `DsImplDestroy`, `ResetForTesting`.
- Dependencies: `perfetto/public/abi/data_source_abi.h`.
- Integration role: allows tests to clean global/TLS state and tear down registered data-source implementations after `Tracing::ResetForTesting`.
- Risks: comments explicitly constrain use to testing scenarios with no concurrent tracing.
- Study notes: this header is exposed through the `for_testing` GN target, not normal public API.
