# Research: sources/llvm-project/llvm/test/tools/llvm-nm/wasm/dylink.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-nm/wasm/dylink.yaml`
Purpose: tests `llvm-nm` output for symbols exported from a dylink-enabled WebAssembly module, including weak export metadata. Important symbols/configuration: `dylink.0` custom section with `ExportInfo` marking `weak_var` as weak, plus exported function/global/global symbols. Dependencies/integration: `llvm-nm` must combine wasm export tables and custom dylink metadata into nm-style symbol classes (`T`, `D`, `W`). Risks/study notes: weak-ness comes from dylink metadata, not just the normal linking section.
