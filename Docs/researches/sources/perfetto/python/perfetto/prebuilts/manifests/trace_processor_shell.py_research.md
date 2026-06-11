# Research: sources/perfetto/python/perfetto/prebuilts/manifests/trace_processor_shell.py

Source group: `group-007480-8eeea59c7773`
Grouped report: `Docs/researches/groups/group-007480-8eeea59c7773_research.md`

## `sources/perfetto/python/perfetto/prebuilts/manifests/trace_processor_shell.py`
- Generated manifest `TRACE_PROCESSOR_SHELL_MANIFEST` for the `trace_processor_shell` executable across desktop and Android targets.
- Notable configuration: desktop entries carry `platform`/`machine` matching data, while Android entries rely on explicit `arch` selection and omit host-platform fields.
- Integration role: allows Python wrappers to resolve and fetch the correct `trace_processor_shell` binary, including the executable suffix on Windows.
- Risks/study notes: version pin is `v55.3`; manifest completeness is critical because missing or empty URLs are treated specially by the fetcher.
