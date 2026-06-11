# Research: sources/perfetto/python/tools/tracebox.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/tracebox.py`
Purpose: launcher shim for the `tracebox` prebuilt.

Important symbols/configuration: same bash/python trampoline structure as `tools/trace_processor.py`, but targets `TRACEBOX_MANIFEST`.

Dependencies/integration: used by other tools when sideloading or local tracing is needed.

Risks/study notes: pure delegation wrapper.
