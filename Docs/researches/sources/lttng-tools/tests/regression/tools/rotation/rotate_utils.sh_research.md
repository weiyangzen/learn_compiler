# Research: sources/lttng-tools/tests/regression/tools/rotation/rotate_utils.sh

Source group: `group-007345-19a363b1ac0a`
Grouped report: `Docs/researches/groups/group-007345-19a363b1ac0a_research.md`

## `sources/lttng-tools/tests/regression/tools/rotation/rotate_utils.sh`
- Purpose: shared shell helpers for rotation tests, including path cleanup, archive-name pattern validation, timer-rotation checks, and archive-count waiting.
- Important symbols: `clean_path()`, `get_chunk_pattern()`, `validate_test_chunks()`, `rotate_timer_test()`, and `trace_until_n_archives()`.
- Dependencies: Bash `extglob`, GNU `date -d`, external validation helpers like `validate_trace_count`/`validate_trace_empty`, and environment variables such as `$SESSION_NAME` and `$EVENT_NAME`.
- Integration role: abstracts common assertions about archive directory naming and per-chunk event distribution.
- Risks: spelling variable `tommorow` is harmless but sloppy; many expansions are unquoted; date logic is local-time dependent and only accounts for today/tomorrow rollover.
- Study note: `get_chunk_pattern()` effectively codifies the expected on-disk archive naming scheme.
