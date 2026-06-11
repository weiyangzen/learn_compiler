# Research: sources/lttng-tools/src/common/filter/filter-visitor-generate-ir.cpp

Source group: `group-007333-bbcfb048ce0f`
Grouped report: `Docs/researches/groups/group-007333-bbcfb048ce0f_research.md`

## `sources/lttng-tools/src/common/filter/filter-visitor-generate-ir.cpp`
- Purpose: lowers parsed AST into typed IR and enforces many semantic constraints during construction.
- Important symbols/config: `generate_ir_recursive`, `make_op_load_*`, `create_load_expression`, unary/binary constructors, `filter_visitor_ir_generate`, and `filter_ir_free`. `get_literal_string_type` classifies plain vs trailing-star vs full-star glob patterns.
- Dependencies/integration/risks: depends on parser-produced AST link structure and `strutils_*` helpers for glob classification. Integration role is pivotal: later validation and bytecode emission assume this IR shape. Important study note: binary arithmetic (`* / % + -`) is currently rejected with “not supported”, while comparisons, logical ops, bitwise ops, literals, nested expressions, and field/context references are accepted.
