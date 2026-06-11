# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLog/log_selection_aggregator.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLog/log_selection_aggregator.ts`
- Purpose: area-selection aggregator for Android logs, producing a temporary SQL table and pivotable aggregation tab content.
- Key symbols: `AndroidLogSelectionAggregator`, `probe()`, `prepareData()`, `getColumnDefinitions()`.
- Dependencies: aggregation adapter interfaces, `ANDROID_LOGS_TRACK_KIND`, `Trace.selection.selectSqlEvent`, `Anchor`, `Icons.UpdateSelection`.
- Integration role: when the selected area covers log tracks, it snapshots matching logs into a temp table named by aggregator id and exposes grouping by `tag` and `prio`.
- Risks/study notes: time filtering is inclusive on both ends; if selected tracks are summary tracks without `utid` tags, the query widens to all logs in the time window; table name is fixed (`android_log_aggregation`), so concurrent reuse assumes lifecycle isolation by the aggregation system.
