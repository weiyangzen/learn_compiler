# Research: sources/perfetto/ui/src/plugins/com.android.Bluetooth/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.Bluetooth/index.ts`
- Purpose: long-battery-style Bluetooth analysis plugin that adds many statsd-derived slice and counter tracks.
- Key symbols/config: dataset builders/constants like `bleScanDataset`, `BLE_RESULTS_DATASET`, `BT_ACTIVITY`, `BT_QUALITY_REPORTS_DATASET`, `BT_BYTES_DATASET`.
- Dependencies: `AndroidLongBatterySupport`, `StandardGroupsPlugin`, `SourceDataset`, `add_package_name!` macro from support plugin’s package lookup setup.
- Integration role: materializes a “Bluetooth” group only when feature detection sees relevant Bluetooth/BLE atoms.
- Risks/study notes: most datasets are derived from `Statsd Atoms` slices and `EXTRACT_ARG`; correctness depends on atom naming stability; `BT_ACTIVITY` uses bit-twiddling over packed state fields, so any encoding change breaks semantics.
