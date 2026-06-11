# Research: sources/perfetto/src/trace_processor/plugins/wattson/gen_wattson_curves.py

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/wattson/gen_wattson_curves.py`
Purpose: generator that validates curve CSV schemas, unions rows across device files, serializes them into a little-endian columnar binary format, and emits a compressed C++ blob header. Important symbols/configuration: `SCHEMAS`, `_read_csv`, `_coerce`, `_serialize`, and `emit_compressed_array`; layout stores `row_count`, a string table, then column-wise payloads. Dependencies are Python stdlib CSV/struct plus `python.tools.cpp_blob_emitter`. Integration role: build-time ABI between source CSV assets and runtime `WattsonCurvesTableFunction` parser. Risks: runtime parser and generator must stay perfectly aligned on endianness, string-table encoding, column order, and numeric sizes; empty CSVs are rejected; strings over 65535 bytes error. Study notes: input files are sorted for deterministic output, and string columns are deduplicated by first appearance for better compression.
