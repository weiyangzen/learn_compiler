# Research: sources/perfetto/src/trace_processor/plugins/developer_functions/dataframe_query_plan_decoder.cc

Source group: `group-007530-edb6853ffa9b`
Grouped report: `Docs/researches/groups/group-007530-edb6853ffa9b_research.md`

## `sources/perfetto/src/trace_processor/plugins/developer_functions/dataframe_query_plan_decoder.cc`
Implements `__intrinsic_dataframe_query_plan_decoder`, a static table function that deserializes a dataframe query plan string and emits `BytecodeToString()` rows into a generated table. Integration is gated by `trace_context_->config.enable_dev_features`; risk is that malformed or unexpected serialized plans rely on `Deserialize` behavior without explicit local error handling beyond input type checks.
