# Research: sources/perfetto/src/trace_processor/plugins/math_functions/math.cc

Source group: `group-007531-775d179642b3`
Grouped report: `Docs/researches/groups/group-007531-775d179642b3_research.md`

## `sources/perfetto/src/trace_processor/plugins/math_functions/math.cc`
Registers three scalar SQLite functions: `__intrinsic_ln`, `__intrinsic_exp`, and `__intrinsic_sqrt`. Each accepts one numeric argument, returns `NULL` for incompatible types, and `Ln` additionally returns `NULL` for non-positive inputs instead of an error. Dependencies are C math, SQLite value/result helpers, and plugin registration. Integration role: internal numeric primitives likely wrapped by higher-level SQL. Risks/study notes: behavior is permissive rather than strict, which can hide data issues in SQL pipelines.
