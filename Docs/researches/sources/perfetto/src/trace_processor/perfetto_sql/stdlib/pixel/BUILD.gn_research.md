# Research: sources/perfetto/src/trace_processor/perfetto_sql/stdlib/pixel/BUILD.gn

Source group: `group-007526-1838b29d2e43`
Grouped report: `Docs/researches/groups/group-007526-1838b29d2e43_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/scroll_jank_v4.sql`
Purpose: defines Chrome ScrollJankV4 analysis tables. `_chrome_scroll_jank_v4_sub_slice` normalizes sub-slice lookup across trace formats, `chrome_scroll_jank_v4_results` exposes frame-level metric outputs, and `chrome_scroll_jank_v4_reasons` expands repeated per-reason args.

Important symbols/configuration: `_chrome_scroll_jank_v4_sub_slice` switches between `result_id`-based joins and `descendant_slice(main_slice.id)` fallback via `has_result_id`; `chrome_scroll_jank_v4_results` extracts many `scroll_jank_v4.*` args from `slice.arg_set_id`; `first_event_latency_id` is derived from `first_scroll_update_type`; presentation/begin-frame timestamps come from named sub-slices. `chrome_scroll_jank_v4_reasons` parses indexed arg keys via glob/substring prefix extraction.

Dependencies: core `slice`, `args`, `descendant_slice`, `extract_arg`; joins conceptually to `chrome_event_latencies` through exposed event-latency IDs.

Integration role: this is a compatibility layer over evolving Chrome trace schemas, intended to give downstream metrics one stable table for ScrollJankV4 frames and another for jank reasons.

Risks/study notes: fallback descendant matching is explicitly weaker and misses some final instant sub-slices; the `GROUP BY id` + bare `dur` relies on SQLite’s documented “bare column from min row” behavior; several comments note older Chrome versions produce wrong/null `begin_frame_ts` or `presentation_ts`, so consumers need version-awareness.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer.sql`
Purpose: version-agnostic wrapper over Speedometer 2.1 and 3 modules.

Important symbols/configuration: includes `chrome.speedometer_2_1` and `chrome.speedometer_3`; `_chrome_speedometer_version()` picks the version with the larger measure count; `chrome_speedometer_measure` and `chrome_speedometer_iteration` union both versions then filter to the chosen one; `chrome_speedometer_score()` and `chrome_speedometer_renderer_main_utid()` dispatch with `iif`.

Dependencies: hard dependency on both versioned modules and their exported tables/functions.

Integration role: provides a single API surface for queries that do not want version branching.

Risks/study notes: version selection is heuristic by row count, not explicit metadata; traces containing partial data from both versions could pick the wrong branch.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer_2_1.sql`
Purpose: reconstructs Speedometer 2.1 benchmark measures, iterations, aggregate score, and renderer main thread from user timing slices.

Important symbols/configuration: `_chrome_speedometer_2_1_mark_name` enumerates expected suite/test/mark combinations; `chrome_speedometer_2_1_measure` ranks marks per name into iterations, uses `lag` to align `start/sync-end/async-end`, filters to `mark_count = 3`, then emits `sync` and `async` measures; `chrome_speedometer_2_1_iteration` computes per-suite totals and iteration geomean/score using `exp(avg(ln(...)))`; score formula is `1000 / geomean * 60 / 3`.

Dependencies: `slice`, `thread_track`, window functions, `blink.user_timing` category.

Integration role: converts raw timing marks into benchmark-friendly intervals and summary stats, then feeds the umbrella `speedometer.sql`.

Risks/study notes: relies on exact mark names and complete triplets, so truncated traces silently drop tests; `chrome_speedometer_2_1_renderer_main_utid()` selects all matching tracks and returns `utid` without limiting, so multi-thread ambiguity depends on caller expectations.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/speedometer_3.sql`
Purpose: same role as the 2.1 module but for Speedometer 3’s different mark structure.

Important symbols/configuration: `_chrome_speedometer_3_measure_name` enumerates expected benchmark measures; `_chrome_speedometer_3_iteration_slice` parses `iteration-*` slice names and validates numeric suffixes; `chrome_speedometer_3_measure` joins measure slices into enclosing iteration slices by timestamp containment; `chrome_speedometer_3_iteration` computes suite totals, geomean, and score `1000.0 / geomean`; renderer-main lookup synthesizes `-start` events from known measure names.

Dependencies: `slice`, `thread_track`, `cast_int!`, `blink.user_timing`.

Integration role: canonicalizes Speedometer 3 traces for the wrapper module.

Risks/study notes: iteration assignment is interval-containment based, so malformed overlapping iteration slices would misassociate measures; renderer-thread inference again assumes a single relevant track.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/startups.sql`
Purpose: derives Chrome startup events and launch causes.

Important symbols/configuration: `_startup_start_events` coalesces `Startup.ActivityStart` and `Startup.TimeToFirstVisibleContent2` keyed by `startup.activity_id` and `browser_upid`; `_launch_causes` extracts `startup.launch_cause`; `chrome_startups` assigns synthetic IDs via `row_number()` ordered by startup time.

Dependencies: `thread_slice`, `process_slice`, `extract_arg`.

Integration role: surfaces one startup table even when only partial startup instrumentation exists.

Risks/study notes: `UNION ALL` plus later `DISTINCT` cleans duplicated activity IDs but still trusts argument consistency; if both start and visible-content slices are missing for an activity, it never appears.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/tasks.sql`
Purpose: large task-classification module for Chrome scheduler tasks, mojo IPC handling, Java-view-related work, navigation tasks, and a unified `chrome_tasks` view.

Important symbols/configuration: helper functions classify ancestors, extract mojo hashes/frame types, map navigation IPC hashes to readable names, format posted-from info, and identify top-level/Java categories. `_chrome_mojo_slices` merges old and new mojo tracing styles. `_chrome_java_views` trims and filters Java slice names, tagging screenshot ancestry. `chrome_scheduler_tasks` exposes scheduler task metadata. `_chrome_tasks` merges non-embedded top-level slices, Java-only slices, mojo-derived renames, Java-view task names, and navigation specializations.

Dependencies: extensive use of `slice`, `thread_track`, `thread`, `process`, `ancestor_slice`, `descendant_slice`, `args`, and various Perfetto SQL functions.

Integration role: foundational Chrome execution-unit normalization; likely reused by higher-level Chrome performance analyses.

Risks/study notes: many heuristics are trace-version-specific and string-based; category matching (`*toplevel*`, `*Java*`) can over/under-include; several TODOs admit type-model cleanup is pending; mojo classification intentionally avoids sync-call false positives but still depends on first descendant top-level slice.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/vsync_intervals.sql`
Purpose: exposes VSync-to-VSync timing and an average VSync interval helper.

Important symbols/configuration: `chrome_vsync_intervals` uses `lead(ts)` partitioned by `track_id`; `chrome_calculate_avg_vsync_interval(begin_ts, end_ts)` averages `time_to_next_vsync` within a window and falls back to `1e+9 / 60`.

Dependencies: `slice` table; assumes `name = "VSync"` events exist.

Integration role: utility for frame/gesture metrics that need refresh-rate estimates.

Risks/study notes: fallback assumes 60Hz; multi-track VSync sources are averaged together only if caller queries the table directly; boundary condition uses strict `>` and `<`, excluding endpoints.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/chrome/web_content_interactions.sql`
Purpose: simple extraction of web-content interaction events.

Important symbols/configuration: `chrome_web_content_interactions` reads `process_slice` rows named `Web Interaction`, exposes ID/ts/dur, and extracts `web_content_interaction.type` plus renderer `upid`.

Dependencies: `process_slice`, `extract_arg`; includes `slices.with_context` but does not use its symbols visibly here.

Integration role: minimal normalized interface for InteractionToFirstPaint-style Chrome interactions.

Risks/study notes: comments say one row is the primary/longest event for an interaction, but the implementation simply selects matching slices; any deduplication must already have happened in `process_slice` source data.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/BUILD.gn`
Purpose: GN source-set registration for the `counters` stdlib module.

Important symbols/configuration: `perfetto_sql_source_set("counters")` exports `global_tracks.sql` and `intervals.sql`.

Dependencies: imports `perfetto_sql.gni`.

Integration role: build manifest for SQL module packaging.

Risks/study notes: no declared deps, so these files are expected to be self-contained or only use intrinsic/global functionality.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/global_tracks.sql`
Purpose: helper to test whether a counter track’s dimension args contain only `name`.

Important symbols/configuration: `_counter_track_is_only_name_dimension(track_id)` checks `counter_track.dimension_arg_set_id` joined to `args` and rejects any key other than `name`.

Dependencies: `counter_track`, `args`.

Integration role: likely used by higher-level counter utilities to distinguish globally keyed tracks from richly dimensioned ones.

Risks/study notes: empty dimension arg sets return true; semantics depend on `dimension_arg_set_id` encoding all dimensions through `args`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/counters/intervals.sql`
Purpose: generic “counter to intervals” macro.

Important symbols/configuration: `counter_leading_intervals(counter_table)` calls C++ intrinsic `__intrinsic_counter_intervals("leading", trace_end(), ...)` after aggregating per-track rows with `__intrinsic_counter_per_track_agg`; returns `id/ts/dur/track_id/value/next_value/delta_value`.

Dependencies: Perfetto intrinsics and a counter-like input schema with `id, ts, track_id, value`.

Integration role: core primitive reused by CPU frequency/idle and memory high-watermark modules.

Risks/study notes: relies on stable per-track ordering by `ts`; final interval extends to `trace_end()`, which is correct for trace-wide summaries but may surprise local-window consumers.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/BUILD.gn`
Purpose: GN manifest for export helpers.

Important symbols/configuration: source set `export` is empty by default; if `!build_with_chromium`, adds `to_firefox_profile.sql` and `to_svg.sql` because Chromium builds omit SQLite JSON functions.

Dependencies: `perfetto_sql.gni`, GN arg `build_with_chromium`.

Integration role: build-time gating around JSON-dependent SQL features.

Risks/study notes: consumers in Chromium builds should not expect these SQL modules to exist.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/to_firefox_profile.sql`
Purpose: exports Perfetto trace/profile data to Firefox Profiler JSON schema.

Important symbols/configuration: a family of helper functions build JSON tables (`_export_firefox_*`). `_export_to_firefox_table` materializes denormalized stack/frame/function/string indices from `perf_sample`, `stack_profile_callsite`, `stack_profile_frame`, and inline symbols. Thread export composes samples, stackTable, frameTable, stringArray, funcTable, and empty marker/resource/native-symbol tables. `export_to_firefox_profile()` builds the top-level profile JSON.

Dependencies: heavy use of JSON SQL functions, `perf_sample`, stack-profile tables, `thread`, `process`, and a materialized intermediate table for performance.

Integration role: bridges Perfetto sampling data into Firefox’s profiler ecosystem.

Risks/study notes: assumes sampling-only profile features; many Firefox schema fields are stubbed/empty; threads are exported for every `thread` row, even those without samples, unless filtered elsewhere by joins; comments note performance sensitivity around stack-table lookups.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/export/to_svg.sql`
Purpose: converts traces into interactive SVG timelines with slices, thread states, and counters.

Important symbols/configuration: utility functions handle XML escaping, duration/number formatting, geometry scaling, colors, and SVG element generation. `_intervals_to_positions` is the core geometry macro, adding group metadata and counter scaling. `_svg_from_positions*`, `_generate_tracks_by_group*`, and `_combine_track_svgs` build labeled/unlabeled tracks and full SVG documents. `_svg_timeline` and `_svg_timeline_with_counters` are the main convenience macros.

Dependencies: many Perfetto SQL macro features, window/group functions, optional `href`, and expected input schemas for slice/thread-state/counter tables.

Integration role: a reusable rendering pipeline for emitting trace subsets as standalone SVG artifacts.

Risks/study notes: substantial string concatenation/query nesting may be expensive on large traces; several calculations guard against counter divide-by-zero, but label/layout assumptions are still heuristic; width cutoffs can silently drop very short intervals.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/BUILD.gn`
Purpose: GN manifest for graph algorithms.

Important symbols/configuration: exports `dominator_tree.sql`, `hierarchy.sql`, `partition.sql`, `scan.sql`, `search.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: packages general-purpose graph utilities for other modules.

Risks/study notes: none in build file beyond source ordering.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/dominator_tree.sql`
Purpose: public macro for computing dominator trees over directed graphs.

Important symbols/configuration: `graph_dominator_tree(graph_table, root_node_id)` wraps intrinsic `__intrinsic_dominator_tree` and binds output columns `node_id`, `dominator_node_id`.

Dependencies: input graph must expose `source_node_id`, `dest_node_id`; relies on intrinsic implementation and dense uint32-like IDs.

Integration role: generic graph-analysis building block, with heap-graph example in comments.

Risks/study notes: requires a single root-reachable connected component; violating density/connectivity assumptions can cause undefined behavior or huge allocations.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/hierarchy.sql`
Purpose: tree ancestor reachability helper.

Important symbols/configuration: includes `graphs.search`; `_tree_reachable_ancestors_or_self(tree, start_nodes)` inverts tree edges (`id -> parent_id`) and delegates to `graph_reachable_dfs!`, returning ancestor IDs.

Dependencies: visible dependency on `graph_reachable_dfs!`.

Integration role: thin composition layer for tree-structured data.

Risks/study notes: assumes a proper tree shape; cycles in `parent_id` would break DFS semantics.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/partition.sql`
Purpose: structurally partitions a tree into a forest by grouping key.

Important symbols/configuration: `tree_structural_partition_by_group(tree_table)` delegates to intrinsic `__intrinsic_structural_tree_partition`, rebinding outputs to `id`, `parent_id`, `group_key`.

Dependencies: dense tree IDs and intrinsic support.

Integration role: lets downstream analyses preserve within-group ancestry while severing cross-group edges.

Risks/study notes: comments explicitly warn about dense-ID assumptions and memory blowups.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/scan.sql`
Purpose: generic graph “scan” and aggregating-scan abstractions over intrinsic graph engines.

Important symbols/configuration: helper metasql macros (`_graph_scan_df_agg`, `_graph_scan_bind`, `_graph_scan_select`) drive tokenized column plumbing. `_graph_scan` and `_graph_aggregating_scan` serialize `step_query`/`agg_query` and feed `__intrinsic_graph_scan` / `__intrinsic_graph_aggregating_scan`.

Dependencies: relies on advanced Perfetto metasql intrinsics and bounded column-list size (hardcoded c1..c7).

Integration role: low-level programmable graph traversal/propagation foundation.

Risks/study notes: only up to seven scan/agg columns are wired; queries are stringified and executed by intrinsic machinery, so schema mismatches are easy to create and hard to debug.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/graphs/search.sql`
Purpose: generic DFS/BFS reachability, next-sibling lookup, and weighted bounded DFS.

Important symbols/configuration: `graph_reachable_dfs` and `graph_reachable_bfs` wrap `__intrinsic_dfs` / `__intrinsic_bfs`; `graph_next_sibling` is a SQL window-function helper over `(node_parent_id, sort_key)`; `graph_reachable_weight_bounded_dfs` uses repeated-field based intrinsic traversal with root-specific target weights and floor/ceiling semantics.

Dependencies: graph tables with specific column names; intrinsic graph/search support.

Integration role: foundational traversal module used directly and by `graphs.hierarchy`.

Risks/study notes: comments again stress dense uint32-like IDs; weighted DFS creates temp tables to stabilize references, indicating intrinsic interface fragility; typo in comments says BFS in DFS section but implementation is clear.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/BUILD.gn`
Purpose: GN manifest for interval utilities.

Important symbols/configuration: exports `create_intervals.sql`, `fill_gaps.sql`, `intersect.sql`, `mipmap.sql`, `overlap.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: packages reusable interval algebra utilities.

Risks/study notes: none beyond manifest composition.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/create_intervals.sql`
Purpose: creates intervals by matching each start timestamp with the next strictly greater end timestamp.

Important symbols/configuration: `_interval_create(starts_table, ends_table)` sorts both sides, aggregates timestamps into intrinsic sets, and calls `__intrinsic_interval_create`; output is `(ts, dur)`.

Dependencies: intrinsic `__intrinsic_interval_create`; input tables need only `ts`.

Integration role: efficient primitive for event-pairing patterns.

Risks/study notes: semantics are strictly “next greater end,” so equal timestamps are not matched; unmatched starts are simply omitted by intrinsic behavior implied here.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/fill_gaps.sql`
Purpose: fills uncovered time gaps so every group has contiguous coverage from `trace_start()` to `trace_end()`.

Important symbols/configuration: `_intervals_fill_gaps(group_cols, data_cols, data)` uses metasql unparenthesizing and unions source rows with leading, trailing, missing-group, empty-input, and between-slice gap rows, populating `data_cols` with NULL via `__ifg_null`.

Dependencies: `std.metasql.unparenthesize`, trace boundary functions, ordered non-overlapping source intervals per group.

Integration role: normalization helper for time-series/state tables.

Risks/study notes: assumes no overlaps within a group; grouping with `(NULL)` is supported but means window partitioning/grouping on null expressions; final `ORDER BY ts` ignores grouping, so consumers needing per-group order must re-sort.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/intersect.sql`
Purpose: generalized interval intersection toolkit.

Important symbols/configuration: helper metasql macros drive interval aggregation and result rebinding. `_interval_intersect` intersects up to 15 tables plus up to 4 partition columns via intrinsic `__intrinsic_interval_intersect`; `_interval_intersect_with_col_names` adapts arbitrary id/ts/dur column names; `_interval_intersect_single` intersects a literal interval with a table; `interval_self_intersect` atomizes a set of overlapping intervals into endpoint-defined segments.

Dependencies: intrinsic interval tree/intersection support; extensive token/metasql machinery.

Integration role: core interval algebra primitive reused across many Linux and export modules.

Risks/study notes: hard limits are encoded directly (15 input tables, 4 agg columns); many helpers assume ordered input; `interval_self_intersect` preserves end markers as zero-duration rows, which downstream code must handle correctly.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/mipmap.sql`
Purpose: builds coarse “mipmap” representations by bucketizing intervals and picking the dominant group per bucket.

Important symbols/configuration: `_mipmap_bucket_metadata` computes per-partition range and bucket count; `_mipmap_buckets_table` recursively generates fixed-size buckets; `_mipmap_merged` intersects source slices with buckets, ranks `group_hash` by overlap duration, then merges adjacent buckets with same dominant group into larger intervals.

Dependencies: includes `intervals.intersect`; expects source slices with IDs, partition column, `ts`, `dur`, and `group_hash`.

Integration role: downsampling/compression helper for large interval visualizations or summaries.

Risks/study notes: recursive bucket generation can be expensive for long spans/small buckets; dominance is overlap-duration-based with tie-breaks on earliest original ts and `group_hash`; bucketized output is approximate and may bias toward long-lived slices.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/intervals/overlap.sql`
Purpose: overlap counting, overlap checks, hierarchy flattening, and interval merge helpers.

Important symbols/configuration: `intervals_overlap_count`/`intervals_overlap_count_by_group` convert intervals into delta events and cumulative counts; `_intervals_overlap_in_table` detects overlaps by comparing each end to next start; `_intervals_merge_root_and_children*` combine root/child interval hierarchies; `_intervals_flatten` partitions a rooted hierarchy into non-overlapping “active leaf” spans; `interval_merge_overlapping` and `interval_merge_overlapping_partitioned` merge overlapping/adjacent intervals.

Dependencies: includes `intervals.intersect`, `android.monitor_contention`, and metasql unparenthesize.

Integration role: broad interval utility module reused by block I/O and other higher-level analyses.

Risks/study notes: open-ended intervals (`dur = -1`) are specially excluded in several places; flattening assumes children never exceed ancestor duration; partitioned merge depends on correctly ordered `ts` and non-negative durations.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/BUILD.gn`
Purpose: GN manifest for Linux stdlib bundle.

Important symbols/configuration: sources are `block_io.sql`, `devfreq.sql`, `irqs.sql`, `threads.sql`; deps are `cpu`, `memory`, `perf`.

Dependencies: imported `perfetto_sql.gni`, plus module deps.

Integration role: top-level Linux package entrypoint.

Risks/study notes: build dependency graph makes CPU/memory/perf modules transitively available to Linux consumers.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/block_io.sql`
Purpose: Linux block I/O queue-depth and device-ID helpers.

Important symbols/configuration: `linux_active_block_io_operations_by_device` joins `slice` to `track.type = 'block_io'`, extracts `block_device`, and uses `intervals_overlap_count_by_group!` to compute concurrent ops; `linux_device_major_id` and `linux_device_minor_id` decode Linux `dev_t`.

Dependencies: `intervals.overlap`, `slice`, `track`, `extract_arg`.

Integration role: translates block I/O slices into queue-depth time series and utility decoding functions.

Risks/study notes: assumes track dimension args carry `block_device`; device ID bit arithmetic is specific to the encoded userland `dev_t` layout.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/BUILD.gn`
Purpose: GN manifest for Linux CPU utilities.

Important symbols/configuration: exports frequency/idle/idle_stats/idle_time_in_state; depends on `utilization`.

Dependencies: `perfetto_sql.gni`, `utilization` module.

Integration role: groups CPU-specific metrics under one package.

Risks/study notes: no issues beyond dependency layering.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/frequency.sql`
Purpose: turns CPU frequency counters into constant-value intervals.

Important symbols/configuration: `cpu_frequency_counters` uses `counter_leading_intervals!` over `counter` joined to `cpu_counter_track.name = 'cpufreq'`, casts `value` to `freq`, and joins through `cpu_counter_track` to `cpu` to expose both `ucpu` and logical `cpu`.

Dependencies: `counters.intervals`, `counter`, `cpu_counter_track`, `cpu`.

Integration role: base table for later cycle/utilization computations.

Risks/study notes: requires matching machine/cpu join; missing frequency data propagates as nulls into downstream cycle estimates.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle.sql`
Purpose: turns CPU idle-state counters into intervals.

Important symbols/configuration: `cpu_idle_counters` uses `counter_leading_intervals!` over `cpuidle` tracks; converts sentinel `4294967295` to `-1` for active state.

Dependencies: `counters.intervals`, `counter`, `cpu_counter_track`.

Integration role: basis for idle-state summaries and percentages.

Risks/study notes: active-state encoding is trace-format-specific; comments mention null/undefined states but query only casts values and does not add extra validation.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle_stats.sql`
Purpose: aggregate idle-state statistics per CPU core.

Important symbols/configuration: `cpu_idle_stats` groups `cpu_idle_counters` for `idle >= 0`, remaps state to `(idle + 1)`, computes count/sum/avg duration and idle percentage against total per CPU.

Dependencies: `linux.cpu.idle`.

Integration role: simple summary table for C-state residency.

Risks/study notes: total denominator includes active periods from `cpu_idle_counters`, which matches comment intent; state renumbering makes C0 absent here and shifts reported state values.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/idle_time_in_state.sql`
Purpose: compute per-state incremental residency percentages from sysfs cpuidle counters.

Important symbols/configuration: `linux_per_cpu_idle_time_in_state_counters` extracts `cpu_idle_state` tracks, computes deltas with `lag`, converts elapsed ns to us via `time_to_us`, caps percentage at 100, and synthesizes `C0` by subtracting other states from total time slice. `linux_cpu_idle_time_in_state_counters` aggregates across CPUs.

Dependencies: `time.conversion`, `counter`, `track`, `extract_arg`.

Integration role: complements event-based idle tables with sysfs counter-based residency.

Risks/study notes: `cpu_counts_per_machine` is defined but unused; negative/over-100 artifacts are clamped only in final percentage/C0 formulas; assumes monotonic counters.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/BUILD.gn`
Purpose: GN manifest for CPU utilization/cycle submodule.

Important symbols/configuration: exports `general.sql`, `process.sql`, `slice.sql`, `system.sql`, `thread.sql`, `thread_cpu.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: groups all cycle/utilization derivations.

Risks/study notes: ordering matters because higher-level files include lower-level ones.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/general.sql`
Purpose: shared helpers and base joins for CPU utilization and cycle metrics.

Important symbols/configuration: partition helpers `_partition_start/_partition_count/_partitions/_interval_partitions`; `_cpu_avg_utilization_per_period` computes runtime fractions over fixed periods from a sched-like table. `_cpu_freq_for_metrics` filters non-null frequency intervals. `_sched_without_id` drops idle threads and open-ended sched rows. `SPAN_LEFT_JOIN` on `_sched_without_id` and `_cpu_freq_for_metrics` yields `_cpu_freq_per_thread`.

Dependencies: `linux.cpu.frequency`, `sched`, `thread`, `SPAN_LEFT_JOIN`.

Integration role: central substrate for all later per-thread/process/system cycle and utilization tables.

Risks/study notes: `_partitions` seeds row generation from `sched`, so very short/empty sched traces could make partition generation brittle as comment notes; join quality depends on aligned `ucpu` partitions and frequency coverage.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/process.sql`
Purpose: process-level CPU utilization and cycle summaries, both trace-wide and interval-limited.

Important symbols/configuration: `cpu_process_utilization_per_period/per_second` filter `sched` by `upid`; `cpu_cycles_per_process` aggregates from `cpu_cycles_per_thread_per_cpu`; interval functions intersect `_cpu_freq_per_thread` with a literal window and compute runtime, awake runtime, cycle sums, min/max/avg frequency; `cpu_process_utilization_in_interval` converts awake runtime to normalized and unnormalized percentages.

Dependencies: `linux.cpu.utilization.general`, `thread_cpu`, `time.conversion`, `intervals.intersect`, `thread`, `process`.

Integration role: public process-facing API over the lower-level thread/CPU frequency join.

Risks/study notes: comments warn interval functions are slow for many windows; awake-time math uses `to_monotonic`, so results intentionally exclude suspend time; average frequency formulas ignore null-freq durations only partially.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/slice.sql`
Purpose: attribute CPU cycle estimates to thread slices.

Important symbols/configuration: `cpu_cycles_per_thread_slice` intersects `thread_slice` with `_cpu_freq_per_thread` partitioned by `utid`, aggregates cycles, and only keeps rows where summed intersection duration equals original slice duration. Interval-limited variant first cuts `thread_slice` to the query window with `_interval_intersect_single!`.

Dependencies: `linux.cpu.utilization.general`, `intervals.intersect`, `slices.with_context`, `thread_slice`.

Integration role: bridges scheduling/frequency metrics back to user-visible slices.

Risks/study notes: equality join on full duration means slices with partial missing frequency coverage yield null metrics; only `dur > 0` and `utid > 0` slices participate.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/system.sql`
Purpose: system-wide CPU utilization and cycle aggregates.

Important symbols/configuration: `cpu_utilization_per_period` and `cpu_utilization_per_second` compute normalized and unnormalized runtime over non-idle sched spans; `cpu_cycles`, `cpu_cycles_in_interval`, `cpu_utilization_in_interval`, `cpu_cycles_per_cpu`, and `cpu_cycles_per_cpu_in_interval` aggregate over `_cpu_freq_per_thread`.

Dependencies: general/thread_cpu modules, `time.conversion`, `intervals.intersect`, `cpu`, `thread`.

Integration role: top-level system metrics analogous to `/proc/stat`-style summaries.

Risks/study notes: same performance caveat for interval functions; normalized utilization divides by `SELECT max(cpu)+1 FROM cpu`, so sparse CPU numbering would distort percentages if present.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/thread.sql`
Purpose: thread-level utilization and cycle summaries.

Important symbols/configuration: `cpu_thread_utilization_per_period/per_second` filter `sched` by `utid`; `cpu_cycles_per_thread` aggregates from `cpu_cycles_per_thread_per_cpu`; interval functions mirror process/system formulas; `cpu_thread_utilization_in_interval` returns both thread and owning process identifiers.

Dependencies: general/thread_cpu modules, `time.conversion`, `intervals.intersect`, `thread`.

Integration role: thread-facing public API.

Risks/study notes: same slow-window caveat; comments label `upid` as “Unique process id” in output but primary grouping is still per `utid`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/cpu/utilization/thread_cpu.sql`
Purpose: lowest-level thread-per-CPU cycle accounting.

Important symbols/configuration: `cpu_cycles_per_thread_per_cpu` aggregates `_cpu_freq_per_thread` by `(utid, ucpu)` and computes runtime/frequency stats; interval version intersects a literal window first.

Dependencies: `linux.cpu.utilization.general`, `intervals.intersect`, `cpu`.

Integration role: shared fact table for system/thread/process rollups.

Risks/study notes: accuracy requires both sched and `power/cpu_frequency` events; average frequency formula divides by runtime and ignores null-frequency spans only in interval version, not base table.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/devfreq.sql`
Purpose: expose Linux devfreq counters, especially ARM DSU frequency.

Important symbols/configuration: `_get_devfreq_counters(device_name)` filters `track.type = 'linux_device_frequency'` and `linux_device` dimension arg via glob, then applies `counter_leading_intervals!`; `linux_devfreq_dsu_counter` unions two name patterns.

Dependencies: `counters.intervals`, `counter`, `track`, `extract_arg`.

Integration role: device-frequency counterpart to CPU frequency utilities.

Risks/study notes: device matching is glob-based and may capture unintended names; comments note data only exists with `devfreq/devfreq_frequency` enabled.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/irqs.sql`
Purpose: normalize hard IRQs, soft IRQs, all IRQs, and interrupt mapping metadata.

Important symbols/configuration: `linux_hard_irqs` filters `track.type = 'cpu_irq'`; `linux_soft_irqs` filters `cpu_softirq`; `linux_irqs` unions them with `is_soft_irq` and null parent for soft IRQs; `linux_interrupt_mapping` exposes `_linux_interrupt_mapping`.

Dependencies: `slices`/`track`, and an intrinsic/internal `_linux_interrupt_mapping`.

Integration role: makes IRQ activity accessible as ordinary slice-like views.

Risks/study notes: `linux_interrupt_mapping` depends on a backing object not defined here; soft IRQs lose parent/preemption structure by design.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/BUILD.gn`
Purpose: GN manifest for Linux memory utilities.

Important symbols/configuration: exports `general.sql`, `high_watermark.sql`, `process.sql`.

Dependencies: `perfetto_sql.gni`.

Integration role: groups process-memory timeline helpers.

Risks/study notes: ordering supports `process` and `high_watermark` includes.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/general.sql`
Purpose: shared process-counter normalization.

Important symbols/configuration: `_all_counters_per_process` converts process counter samples into `(ts, dur)` spans using `lead(ts, ..., end_ts/trace_end()+1) - ts`, keeping `upid/value/track_id/name`.

Dependencies: `counter`, `process_counter_track`, `process`.

Integration role: base view for RSS/swap composition.

Risks/study notes: duration default uses process `end_ts` or `trace_end()` plus one, which is a slightly unusual closed/open interval choice; only counters with non-null `upid` are retained.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/high_watermark.sql`
Purpose: compute per-process RSS high watermark over time.

Important symbols/configuration: builds `with_rss` from `_memory_rss_and_swap_per_process_table`, then `high_watermark_as_counter` uses a window `max(rss) OVER (PARTITION BY upid ORDER BY ts)` and feeds fake `track_id = upid` rows into `counter_leading_intervals!`; final view joins `process` for names/pids.

Dependencies: `counters.intervals`, `linux.memory.process`.

Integration role: turns per-process RSS into a monotonic high-watermark timeline.

Risks/study notes: “id”/“track_id” are explicitly hacked to satisfy counter macro schema; correctness depends on one logical stream per `upid`.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/memory/process.sql`
Purpose: constructs combined per-process RSS and swap timelines.

Important symbols/configuration: `_anon_rss`, `_file_rss`, `_shmem_rss`, `_swap` filter `_all_counters_per_process` by metric name; chained `SPAN_OUTER_JOIN`s align them by `upid`; `_memory_rss_and_swap_per_process_table` casts values; public `memory_rss_and_swap_per_process` computes `rss`, `anon_rss_and_swap`, and `rss_and_swap` using selective `coalesce`.

Dependencies: `linux.memory.general`, `SPAN_OUTER_JOIN`, `process`.

Integration role: primary process memory timeline surface for downstream analysis.

Risks/study notes: coalescing only `shmem_rss` and `swap` intentionally treats missing anon/file RSS as meaningful nulls, so some aggregates remain null; quality depends on span join alignment of asynchronously updated counters.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/BUILD.gn`
Purpose: GN manifest for Linux perf analysis helpers.

Important symbols/configuration: exports `counters.sql`, `samples.sql`, `spe.sql`; conditionally adds `etm.sql` when `enable_perfetto_etm_importer`.

Dependencies: `perfetto_sql.gni`, GN flag.

Integration role: build-time gate for perf/ETM support.

Risks/study notes: ETM SQL availability depends on build config, not trace content alone.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/counters.sql`
Purpose: expose perf-sample-attached counters.

Important symbols/configuration: `linux_perf_counter_for_sample(sample_id, counter_name)` delegates directly to intrinsic `__intrinsic_perf_counter_for_sample`; `linux_perf_sample_with_counters` denormalizes `perf_sample` through intrinsic counter-set tables into one row per sample-counter pair.

Dependencies: perf intrinsics, `counter`.

Integration role: convenient access path for correlated perf sampling and hardware/software counters.

Risks/study notes: denormalized view can explode row count on large traces; delegate function hides implementation details but also limits visible SQL-side validation.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/etm.sql`
Purpose: decode ETM chunk metadata into file-relative instruction addresses.

Important symbols/configuration: `_linux_perf_etm_metadata(chunk_id)` joins decoded instructions to `stack_profile_mapping`, intrinsic ELF metadata, and file names; `rel_pc` calculation adjusts raw address by mapping start, exact offset, and ELF load bias.

Dependencies: ETM intrinsics/tables, `stack_profile_mapping`, ELF/file intrinsics; module only built when ETM importer enabled.

Integration role: symbolization aid for ETM instruction streams.

Risks/study notes: comments indicate this API is in flux (`chunk_id` origin and intrinsic status TODOs); correctness depends on mapping/build-id/ELF metadata consistency.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/samples.sql`
Purpose: summarize perf sample callstacks.

Important symbols/configuration: includes `callstacks.stack_profile`; `_linux_perf_raw_callstacks` expands all `perf_sample.callsite_id` through `_callstacks_for_callsites!`; index on `parent_id` supports later traversal; `linux_perf_samples_summary_tree` joins cumulative counts from `_callstacks_self_to_cumulative!`.

Dependencies: perf samples, callstack helper module, index creation.

Integration role: produces a flamegraph/tree-style summary for perf sampling data.

Risks/study notes: raw callstack table materialization and indexing imply potentially large memory footprint; summary counts are sample counts, not time.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/perf/spe.sql`
Purpose: exposes ARM SPE records with decoded boolean event flags.

Important symbols/configuration: `linux_perf_spe_record` selects from `__intrinsic_spe_record`, projecting timing, addresses, latencies, operation metadata, and many bitmask-derived booleans.

Dependencies: SPE intrinsic table.

Integration role: normalized public view for ARM SPE analysis.

Risks/study notes: two fields use bit 17 (`tme_transaction` and `sve_partial_pred`), which looks suspicious from the visible code; typo `recenty_fetched` is part of the exposed schema unless fixed elsewhere.

## `sources/perfetto/src/trace_processor/perfetto_sql/stdlib/linux/threads.sql`
Purpose: identify Linux kernel threads as processes rooted at PID 2.

Important symbols/configuration: `linux_kernel_threads` builds `pid_2` and its direct children (`parent_pid_2`), unions them, and joins `thread` to expose both process and thread metadata.

Dependencies: `process`, `thread`.

Integration role: convenience table for kernel-thread filtering.

Risks/study notes: only PID 2 and direct children are included; if a trace models kernel threads differently, this heuristic may miss some.
