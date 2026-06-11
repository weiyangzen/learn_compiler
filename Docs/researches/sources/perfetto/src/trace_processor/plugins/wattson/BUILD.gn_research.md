# Research: sources/perfetto/src/trace_processor/plugins/wattson/BUILD.gn

Source group: `group-007532-f976937e91cb`
Grouped report: `Docs/researches/groups/group-007532-f976937e91cb_research.md`

## `sources/perfetto/src/trace_processor/plugins/wattson/BUILD.gn`
Purpose: build rule for the Wattson plugin plus code generation of compressed curve blobs from CSV inputs. Important config: lists per-device CSVs by curve type, uses `perfetto_cpp_blob_header` via custom `_wattson_curve_blob` template and `gen_wattson_curves.py`, then builds runtime sources against generated headers and gzip support. Integration role: converts static power-model CSV assets into embedded compressed C++ arrays exposed via table functions. Risks: manual file lists must stay in sync with available device data; curve blobs are split by curve type rather than device; build depends on generator determinism.
