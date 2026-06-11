# Research: sources/perfetto/src/trace_processor/importers/perf/time_conv_record.h

Source group: `group-007512-424ffba4f10e`
Grouped report: `Docs/researches/groups/group-007512-424ffba4f10e_research.md`

## `sources/perfetto/src/trace_processor/importers/perf/time_conv_record.h`
- Purpose: embeds perf time-conversion parameters and exposes `ConvertTscToPerfTime`.
- Key logic: applies `cap_user_time_short` masking, then computes `time_zero + quot*time_mult + ((rem*time_mult)>>time_shift)`.
- Integration role: used wherever AUX timestamp cycles must be converted into perf clock time.
- Risks/study notes: arithmetic is low-level and ABI-bound to perf’s time conversion record layout; no overflow checks are present.
