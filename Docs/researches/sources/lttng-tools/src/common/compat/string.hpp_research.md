# Research: sources/lttng-tools/src/common/compat/string.hpp

Source group: `group-007328-aada53eb3ccf`
Grouped report: `Docs/researches/groups/group-007328-aada53eb3ccf_research.md`

## `sources/lttng-tools/src/common/compat/string.hpp`
- Purpose: backfills missing libc string/bit helpers with consistent `lttng_*` names.
- Important symbols: `lttng_strnlen`, `lttng_strndup`, `lttng_fls`, `lttng_memrchr`.
- Dependencies/integration: foundational helpers reused widely by buffer, bytecode, and parsing code.
- Risks/study notes: fallback implementations are straightforward; `lttng_memrchr` uses signed `int i` with `size_t n`, so extremely large `n` is not ideal though probably irrelevant in practice here.
