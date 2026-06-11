# Research: sources/perfetto/src/trace_processor/util/symbolizer/BUILD.gn

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/BUILD.gn`
Purpose: build graph for native/breakpad/LLVM symbolization support and tests.

Important symbols/configuration: `perfetto_component("symbolizer")` collects common symbolizer sources. `symbolize_database` is gated by `enable_perfetto_trace_processor`. LLVM support is gated by `enable_perfetto_llvm_symbolizer`, dynamically pulls compiler/link flags via `tools/get_llvm_flags.py`, builds `llvm_symbolizer_wrapper` as a shared library, and exposes `llvm_symbolizer` plus C API headers.

Dependencies/integration: ties together trace-processor-facing symbolization, protobuf deps, and optional test data/library runtime dependencies.

Risks/study notes: LLVM mode hard-fails configure time if `llvm-config` is unavailable while enabled. The runtime design depends on loading `libllvm_symbolizer_wrapper.so`, so build/install layout matters.
