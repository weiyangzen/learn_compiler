# Research: sources/perfetto/ui/release/build_channel.py

Source group: `group-007572-086cf4d966e3`
Grouped report: `Docs/researches/groups/group-007572-086cf4d966e3_research.md`

## `sources/perfetto/ui/release/build_channel.py`
- Purpose: builds one UI release channel and deploys it to `gs://ui.perfetto.dev`, with special handling for shared root HTML and versioned `/v<version>/` artifacts.
- Important symbols/config: `BUCKET_NAME`, `INDEX_CHANNELS`, `CHANNELS`, `CAS_MAX_RETRIES`, `CACHE_NO_CACHE`, `VERSION_ATTR_RE`, `GENERATION_RE`; key flows are `build()`, `upload_versioned_dir()`, `cas_write_html()`, `make_stable_updater()`, and `upload_loose_files()`.
- Dependencies/integration: shells out to `git`, `curl`, `gsutil`, `tools/write_version_header.py`, `tools/install-build-deps --ui`, and `ui/build`; designed for Cloud Build and GCS object-generation CAS semantics.
- Risks/study notes: root HTML mutation depends on a regex finding `data-perfetto_version='...'`, so HTML format changes can break deploys; only `stable` updates loose non-HTML files and seeds body HTML, while `canary`/`autopush` only patch version-map entries; `release` intentionally never touches shared root state.
