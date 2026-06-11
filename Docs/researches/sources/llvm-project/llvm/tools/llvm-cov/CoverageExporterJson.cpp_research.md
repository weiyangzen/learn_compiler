# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageExporterJson.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageExporterJson.cpp`
- Purpose: serializes coverage data to LLVM’s JSON export schema.
- Important symbols/configuration: schema identifiers `LLVM_COVERAGE_EXPORT_JSON_STR` and `LLVM_COVERAGE_EXPORT_JSON_TYPE_STR`; helpers render segments, regions, branches, MC/DC records, expansions, file summaries, and function records; `clamp_uint64_to_int64()` prevents undefined signed narrowing into JSON.
- Dependencies: uses `CoverageReport::prepareFileReports()` for summary computation, `llvm::json::OStream`, and thread pools to pre-render per-file JSON fragments.
- Integration role: `renderRoot()` filters source files, computes totals, emits file-level details, optional function-level details, and top-level metadata/version fields.
- Risks and study notes: per-file rendering is parallelized then sorted by filename for deterministic output; `renderMCDCRecord()` uses `const_cast` because test-vector accessors are non-const; JSON counts are clamped to `int64_t` max rather than emitted as unsigned, which preserves non-negativity but loses exactness for extreme counts.
