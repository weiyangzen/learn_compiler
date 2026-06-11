# Research: sources/lttng-tools/src/common/filter/filter-ir.hpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-ir.hpp`
- Purpose: defines the filter intermediate representation used after AST lowering and before bytecode emission.
- Important symbols/config: `ir_data_type`, `ir_op_type`, `ir_side`, `ir_load_string_type`, `ir_load_expression_type`, plus `ir_op` and its `root/load/unary/binary/logical` variants. String helpers `ir_data_type_str`, `ir_op_type_str`, and `ir_load_expression_type_str` abort on unknown values.
- Dependencies/integration/risks: imports AST enums for operator kinds. `IR_DATA_EXPRESSION` plus `ir_load_expression_op` model field/context lookups step-by-step, which the bytecode visitor later serializes. `IR_DATA_FIELD_REF` and `IR_DATA_GET_CONTEXT_REF` are defined here but not visibly constructed in this subset, suggesting either legacy/unused paths or generation elsewhere.
