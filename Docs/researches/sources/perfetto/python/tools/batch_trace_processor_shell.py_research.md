# Research: sources/perfetto/python/tools/batch_trace_processor_shell.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/batch_trace_processor_shell.py`
Purpose: interactive/batch CLI around `BatchTraceProcessor` for tabular queries and simple histogram/count exploration.

Important symbols/configuration: `TpBatchShell` implements `cmd.Cmd` commands `table`, `histogram`, `vhistogram`, `count`, `close`, `quit`, and `EOF`. `main()` accepts file lists, query file execution, and interactive fallback.

Dependencies/integration: depends on `BatchTraceProcessor`, pandas/numpy, `plotille`, and `TraceProcessorConfig`.

Risks/study notes: `print_percentiles` assumes returned values can be indexed back into `self.files`; duplicate values may pick the first matching file rather than a unique exemplar. Minimal input validation.
