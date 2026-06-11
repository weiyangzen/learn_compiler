# Research: sources/perfetto/python/perfetto/prebuilts/manifests/traceconv.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/prebuilts/manifests/traceconv.py`
- Generated manifest `TRACECONV_MANIFEST` for the `traceconv` conversion tool across macOS, Linux, Android, and Windows.
- Important fields are the same pinned-download metadata used for cache validation and platform selection.
- Integration role: likely used by Python wrappers or scripts to fetch and execute the correct converter binary without building from source.
- Study note: this manifest includes both host-platform fields and Android-only explicit arch entries, matching the resolution logic in `perfetto_prebuilts.py`.
