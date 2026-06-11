# Research: sources/lttng-modules/src/lttng-bytecode-validator.c

Source group: `group-007306-f884b64dcad6`
Grouped report: `Docs/researches/groups/group-007306-f884b64dcad6_research.md`

## `sources/lttng-modules/src/lttng-bytecode-validator.c`
- Purpose: validates raw bytecode before specialization/runtime use, checking structural bounds, control-flow soundness, stack typing, and rejecting unsupported or already-specialized instructions from user input.
- Important symbols/config:
  - Merge-point machinery: `mp_node`, `mp_table`, `merge_point_add_check()`, `merge_points_compare()`.
  - Core passes: `lttng_bytecode_validate_load()` and `lttng_bytecode_validate()`.
  - Validation helpers: `bytecode_validate_overflow()`, `validate_instruction_context()`, `validate_instruction_all_contexts()`, `validate_load()`, `exec_insn()`.
- Dependencies:
  - Uses `vstack` type-flow state and bytecode opcode/operand structs from `lttng-bytecode.h`.
  - Hashing via `jhash_1word` for merge-point buckets.
- Integration role:
  - First defensive barrier for user-supplied bytecode.
  - `validate_load()` specifically ensures callers do not inject already-specialized load instructions.
  - Full validation simulates stack effects and branch joins so later specialization/interpreter code can assume sane control flow and operand classes.
- Risks:
  - Unsupported feature surface is broad: floating point, specialized loads from input, loops, and several advanced ops are rejected.
  - Dynamic typing is allowed in some paths as `REG_TYPE_UNKNOWN`; later passes must refine it correctly.
  - Branch merge consistency is essential: differing stack shapes/types at a join are hard errors.
- Study notes:
  - `bytecode_validate_overflow()` is the low-level size/bounds gate; `exec_insn()` is the abstract execution model; `validate_instruction_context()` enforces type rules at each PC.
  - Control flow is intentionally acyclic: logical `AND`/`OR` record forward merge points, and backward jumps are rejected.
  - This file explains why the interpreter can safely assume many opcodes never appear at runtime.
