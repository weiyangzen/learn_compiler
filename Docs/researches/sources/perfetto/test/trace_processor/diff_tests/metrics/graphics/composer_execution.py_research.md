# Research: sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/composer_execution.py

Source group: `group-007563-4c3f8b92ff88`
Grouped report: `Docs/researches/groups/group-007563-4c3f8b92ff88_research.md`

## `sources/perfetto/test/trace_processor/diff_tests/metrics/graphics/composer_execution.py`
Purpose: synthetic trace for hwcomposer validation/present classification. Important symbols: nested atrace names `CompositionEngine::present`, `HwcPresentOrValidateDisplay`, `HwcPresentDisplay`, `HwcValidateDisplay`, plus worker-thread case via thread `15000`. Dependencies/integration: emitted slices are later grouped by `android/composer_execution.sql` into validation types such as unskipped, skipped, separated, and unknown. Risks/study notes: intentionally includes incomplete validation to ensure ignored/unknown handling; classification depends on slice nesting and thread identity.
