# Research: sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/tables.py

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/experimental_slice_layout/tables.py`
Declares the generated `ExperimentalSliceLayoutTable` schema with SQL name `experimental_slice_layout` and two explicit columns: `id` as a `CppTableId(SLICE_TABLE)` and `layout_depth` as `CppUint32`. Dependencies are the trace processor table generator API and `SLICE_TABLE`. Integration role: schema contract between the C++ table function and generated C++ accessors/spec metadata. Risk/study note: `add_implicit_column=False` means consumers should not expect an auto rowid-style synthetic column.
