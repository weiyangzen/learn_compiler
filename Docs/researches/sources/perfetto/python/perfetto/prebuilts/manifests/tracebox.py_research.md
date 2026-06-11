# Research: sources/perfetto/python/perfetto/prebuilts/manifests/tracebox.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/prebuilts/manifests/tracebox.py`
- Generated manifest `TRACEBOX_MANIFEST` for the `tracebox` binary on macOS, Linux, and Android architectures.
- Structure mirrors other manifests: file name, size, URL, SHA-256, and host matching metadata where relevant.
- Integration role: consumed by the generic prebuilt download/runner utility.
- Study note: no Windows target is present in the visible manifest, so host resolution would fail there unless callers use `soft_fail` or another path.
