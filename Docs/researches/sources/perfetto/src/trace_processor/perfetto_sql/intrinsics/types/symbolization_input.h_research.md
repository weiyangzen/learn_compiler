# Research: sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/symbolization_input.h

Source group: `group-007522-a7e9975f8977`
Grouped report: `Docs/researches/groups/group-007522-a7e9975f8977_research.md`

## `sources/perfetto/src/trace_processor/perfetto_sql/intrinsics/types/symbolization_input.h`
- Purpose: batches symbolization requests for LLVM-backed symbolization.
- Important symbols: `SymbolizationInput::kName = "SYMBOLIZATION_INPUT"`, `requests`, `binary_paths`, `mapping_id_and_address`.
- Dependencies: `llvm_symbolizer_c_api.h`, STL.
- Integration role: packages raw C API requests together with owned string storage and join-back metadata.
- Risks/study notes: comments note that `requests[i].binary_path` points into `binary_paths`; any reallocation or reordering after setup can invalidate pointers.
