# Research: sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer.cc`
Purpose: runtime loader and RAII wrapper for the optional LLVM symbolizer shared library C API.

Important symbols/configuration: `SymbolizationResultBatch` owns/free-callback-managed batch buffers and exposes `GetFramesForRequest` plus `GetErrors`. `LlvmSymbolizer` loads `libllvm_symbolizer_wrapper.so` via `dlopen`, resolves `Create/Destroy/Symbolize/Free` symbols, constructs the underlying symbolizer, and logs batch errors.

Dependencies/integration: depends on POSIX `dlopen`/`dlsym` and the C API header. This is the trace-processor side of the dynamic boundary.

Risks/study notes: deliberately avoids `dlclose`; library handles persist for process lifetime. Failure modes are mostly logged and converted into empty results rather than surfaced as rich statuses.
