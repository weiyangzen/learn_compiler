# Research: sources/perfetto/src/trace_processor/plugins/developer_functions/tables.py

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/developer_functions/tables.py`
Defines `DataframeQueryPlanDecoderTable` with visible `bytecode_str` and hidden `serialized_bc`. The implementation only populates `bytecode_str`, so `serialized_bc` looks reserved/unused in this subset and is worth checking before relying on it.
