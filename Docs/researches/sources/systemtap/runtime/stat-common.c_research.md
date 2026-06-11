# Research: sources/systemtap/runtime/stat-common.c

Source group: `group-007658-4766e00d9a56`
Grouped report: `Docs/researches/groups/group-007658-4766e00d9a56_research.md`

## `sources/systemtap/runtime/stat-common.c`
Shared histogram/statistics helpers used by stat and map aggregation code. Key functions are `_stp_stat_calc_buckets`, `_stp_bucket_to_val`, `_stp_val_to_bucket`, `_stp_stat_print_histogram_buf`, `_stp_stat_print_histogram`, and `__stp_stat_add`, with macros such as `HIST_WIDTH`, `HIST_ELISION`, `HIST_LOG_BUCKET0`, and `STP_MAX_BUCKETS`. Integration role is the common numeric core for count/sum/min/max/variance and histogram bucket math; risks include integer edge cases around bucket sizing and scaling, and the linear-histogram switch in `__stp_stat_add` intentionally falls through to `default`.
