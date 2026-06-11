# Research: sources/perfetto/tools/measure_tp_performance.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/measure_tp_performance.py`
- Purpose: benchmarks trace ingestion in `trace_processor_shell` and captures heap profiles via `heapprofd`.
- Important symbols: `REGEX` extracts “Trace loaded: X MB in Ys (Z MB/s)”; `run_tp_until_ingestion()` waits on stderr until that line appears; `heap_profile_run()` records “max” and “resting” traces; `regular_run()` sums anonymous mappings via `psutil`.
- Dependencies/integration: expects built binaries in `--out` (`traced`, `perfetto`, `trace_processor_shell`, preload library) plus `tools/heap_profile`; uses environment variables like `TRACE_PROCESSOR_NO_MMAP` and `PERFETTO_HEAPPROFD_BLOCKING_INIT`.
- Risks/study notes: `run_tp_until_ingestion()` returns `match[2]` even if no regex match occurred, so early child exit can cause a crash; memory measurement is Linux/process-map specific; `killall` use is blunt; no timeout if stderr stalls.
