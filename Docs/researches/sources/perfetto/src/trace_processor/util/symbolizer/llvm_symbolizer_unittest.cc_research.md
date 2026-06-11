# Research: sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_unittest.cc

Source group: `group-007542-40b377418b0a`
Grouped report: `Docs/researches/groups/group-007542-40b377418b0a_research.md`

## `sources/perfetto/src/trace_processor/util/symbolizer/llvm_symbolizer_unittest.cc`
Purpose: smoke/integration tests for the LLVM symbolizer wrapper when the feature flag is enabled.

Important symbols/configuration: `ConstructDestruct` checks library loading/symbol resolution. `Symbolize` uses fixed addresses against `test/data/test_symbolizer_binary` and expects one normal frame and two frames for an inlined callsite.

Dependencies/integration: gated by `PERFETTO_LLVM_SYMBOLIZER`; depends on test binary build stability and absolute source-path expectations.

Risks/study notes: addresses and file paths are brittle by design; recompiling test data requires fixture updates. This test exercises end-to-end dynamic loading and wrapper behavior, not just API shape.
