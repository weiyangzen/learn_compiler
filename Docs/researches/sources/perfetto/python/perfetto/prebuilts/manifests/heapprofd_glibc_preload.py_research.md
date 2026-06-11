# Research: sources/perfetto/python/perfetto/prebuilts/manifests/heapprofd_glibc_preload.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/prebuilts/manifests/heapprofd_glibc_preload.py`
- Generated manifest constant `HEAPPROFD_GLIBC_PRELOAD_MANIFEST` describing downloadable `libheapprofd_glibc_preload.so` prebuilts.
- Each entry includes `arch`, `file_name`, `file_size`, `url`, `sha256`, `platform`, and allowed `machine` values; visible targets are Linux `amd64`, `arm`, and `arm64`.
- Integration role: data source for generic prebuilt-fetch helpers such as `get_perfetto_prebuilt`.
- Study note: this is pinned release metadata (`v55.3`), so ABI selection is entirely manifest-driven.
