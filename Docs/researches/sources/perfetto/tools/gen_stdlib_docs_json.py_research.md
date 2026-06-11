# Research: sources/perfetto/tools/gen_stdlib_docs_json.py

Source group: `group-007570-35c778ef802e`
Grouped report: `Docs/researches/groups/group-007570-35c778ef802e_research.md`

## `sources/perfetto/tools/gen_stdlib_docs_json.py`
Purpose: generate JSON documentation for Perfetto SQL stdlib modules. Important behavior parses SQL file lists from args or `--input-list-file`, infers `stdlib_path` via `os.path.commonpath`, validates no `../` in relative paths, then uses `parse_all_modules` and `format_docs` to write JSON. Dependencies are stdlib parser utilities and a stable file-layout assumption. Integration role: build/doc generation tooling for published stdlib docs. Risks: common-path inference is fragile when inputs are malformed or cross-rooted, and any parser exception aborts the whole generation.
