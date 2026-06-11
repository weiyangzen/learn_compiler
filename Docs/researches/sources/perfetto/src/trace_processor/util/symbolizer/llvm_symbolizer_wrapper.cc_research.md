# Research: sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_wrapper.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_wrapper.cc`
Purpose: actual LLVM-dependent implementation hidden behind the C ABI shared library.

Important symbols/configuration: `LlvmSymbolizerImpl` configures `llvm::symbolize::LLVMSymbolizer::Options` (`UseSymbolTable`, `Demangle`, linkage-name printing, absolute file paths, etc.). `Symbolize` performs a two-pass algorithm: first collect `DIInliningInfo`/errors and total required memory; then allocate one buffer and pack ranges, frames, errors, and strings contiguously.

Dependencies/integration: directly depends on LLVM DebugInfo/Object APIs and exports the C ABI functions declared in `llvm_symbolizer_c_api.h`.

Risks/study notes: memory layout correctness is critical because all result pointers alias one allocation. `binary_path_len` is ignored. `LlvmSymbolizer_Symbolize` assumes `sym` is valid and does no null guard.
