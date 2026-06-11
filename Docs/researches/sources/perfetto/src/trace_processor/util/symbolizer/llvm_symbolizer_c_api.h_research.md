# Research: sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_c_api.h

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_c_api.h`
Purpose: stable C ABI between Perfetto and the LLVM-backed wrapper shared library.

Important symbols/configuration: defines opaque `LlvmSymbolizer`, `SymbolizationRequest`, `LlvmSymbolizedFrame`, `SymbolizationResultRange`, `SymbolizationError`, and `BatchSymbolizationResult`. Exported functions are create/destroy/symbolize/free, all marked with default visibility.

Dependencies/integration: consumed by both `llvm_symbolizer.cc` and `llvm_symbolizer_wrapper.cc`; designed to flatten C++ LLVM results into a single buffer suitable for dynamic loading boundaries.

Risks/study notes: the buffer ownership model is subtle: `ranges` points to the base allocation and is the pointer passed to `free`. The comment says `binary_path_len` is future-facing; current implementation still assumes null-terminated paths.
