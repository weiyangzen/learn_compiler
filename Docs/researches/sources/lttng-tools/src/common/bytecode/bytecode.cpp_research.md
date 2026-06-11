# Research: sources/lttng-tools/src/common/bytecode/bytecode.cpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/bytecode/bytecode.cpp`
- Purpose: manages growable allocation and emission of LTTng filter/capture bytecode plus relocation side data.
- Important symbols: `bytecode_init`, internal `bytecode_reserve`, `bytecode_push`, `bytecode_push_logical`, helpers for `GET_*` op emission, `lttng_bytecode_copy`.
- Dependencies/integration: depends on alignment helpers, `lttng_fls`, `LTTNG_FILTER_MAX_LEN`, and bytecode structs/opcodes from the paired header; feeds filter engines and event-expression capture generation.
- Risks/study notes: resizing rounds up to power-of-two / doubles capacity; absolute offsets are stored in 16-bit fields for some instructions, so code guards against exceeding filter max; several helpers allocate temporary instruction buffers then copy them into the bytecode arena.
