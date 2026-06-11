# Research: sources/perfetto/src/trace_processor/plugins/winscope_proto_to_args_with_defaults/tables.py

Source group: `group-007534-e3986ba08288`
Grouped report: `Docs/researches/groups/group-007534-e3986ba08288_research.md`

## `sources/perfetto/src/trace_processor/plugins/winscope_proto_to_args_with_defaults/tables.py`
Purpose: declares the generated static table schema `__intrinsic_winscope_proto_to_args_with_defaults`. Important columns are `table_name`, `base64_proto_id`, `flat_key`, `key`, typed value columns (`int_value`, `string_value`, `real_value`), and `value_type`; write-performance flags vary per column. Integration role is the output surface for inflated proto args including defaults. Risks/study: value typing is denormalized into parallel nullable columns plus `value_type`, so downstream consumers must respect that convention.
