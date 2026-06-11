# Research: sources/llvm-project/llvm/utils/yaml-bench/YAMLBench.cpp

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/yaml-bench/YAMLBench.cpp`
- Purpose: benchmarks LLVM’s YAML tokenizer/parser and optionally dumps tokens or canonical YAML.
- Key symbols/config: CLI flags `DumpTokens`, `DumpCanonical`, `Verify`, `MemoryLimitMB`, `UseColor`; helpers `prettyTag`, `dumpNode`, `dumpStream`, `benchmark`, `createJSONText`.
- Dependencies/integration: uses `llvm::yaml` parser APIs, `MemoryBuffer`, `SourceMgr`, `TimerGroup`, and command-line support; benchmark input is synthetic JSON text fed to the YAML parser.
- Risks/study notes: despite filename, benchmark generator creates JSON, relying on YAML’s JSON compatibility; `createJSONText` grows until size threshold with coarse control, so memory use is approximate and can be large.
