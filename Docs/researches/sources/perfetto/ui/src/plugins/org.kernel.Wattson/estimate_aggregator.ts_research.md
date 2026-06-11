# Research: sources/perfetto/ui/src/plugins/org.kernel.Wattson/estimate_aggregator.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/plugins/org.kernel.Wattson/estimate_aggregator.ts`
- Purpose: area-selection aggregator showing Wattson subsystem estimate tracks as average power and total energy over the selected window.
- Important symbols: aggregator id `wattson_plugin_estimate_aggregation`, track-kind filters `CPUSS_ESTIMATE_TRACK_KIND` / `GPUSS_ESTIMATE_TRACK_KIND` / `TPUSS_ESTIMATE_TRACK_KIND`, `getEstimateTracksQuery`, and µW/mW unit toggle.
- Dependencies: generic aggregation interfaces, `RadioGroup`, selected track tags carrying `wattson`, and trace-processor module `wattson.estimates`.
- Integration role: builds a transient SQL view over `_wattson_base_components_avg_mw!` and exposes it through the shared aggregation UI.
- Risk/study note: query text is assembled by concatenating track tag names into SQL column references; correctness depends on those tags matching module output names exactly.
