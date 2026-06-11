# Research: sources/perfetto/ui/src/plugins/com.android.RilModem/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.android.RilModem/index.ts`
Purpose: adds modem/RIL analysis tracks for signal strength, physical channel config, and cell reselection. Key symbols: `MODEM_RIL_STRENGTH`, `MODEM_RIL_CHANNELS_PREAMBLE`, `MODEM_RIL_CHANNELS_DATASET`, `MODEM_CELL_RESELECTION_DATASET`, and helper `rilStrength(...)`. Dependencies/integration: depends on `StandardGroupsPlugin`, `AndroidLongBatterySupport`, `SourceDataset`, and feature gating via `support.features(e).has('track.ril')`. Risks/study notes: SQL is tightly coupled to literal RIL slice text formats and track names (`ScreenState`, `RIL`); several `DROP VIEW/TABLE` statements mutate global SQL namespace during trace load.
