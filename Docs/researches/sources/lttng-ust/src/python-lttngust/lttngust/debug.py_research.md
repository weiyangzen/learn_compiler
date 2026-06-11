# Research: sources/lttng-ust/src/python-lttngust/lttngust/debug.py

Source group: `group-007376-c307a187d43b`
Grouped report: `Docs/researches/groups/group-007376-c307a187d43b_research.md`

## `sources/lttng-ust/src/python-lttngust/lttngust/debug.py`
Purpose: opt-in debug/warning printer controlled by `LTTNG_UST_PYTHON_DEBUG`. Important symbols: `_ENABLE_DEBUG`, `_pwarning`, `_pdebug`; deps: `inspect` only when enabled, `compat._clock()`, `sys.stderr`. Integration role: low-overhead no-op logging by default, with enriched caller-name/timestamp output when debugging is enabled; risk/study note: debug mode uses `inspect.stack()`, which is relatively expensive and intentionally avoided otherwise.
