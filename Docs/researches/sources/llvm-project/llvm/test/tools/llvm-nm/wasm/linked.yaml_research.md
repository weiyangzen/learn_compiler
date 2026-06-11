# Research: sources/llvm-project/llvm/test/tools/llvm-nm/wasm/linked.yaml

Source group: `group-007184-94f788b37b34`
Grouped report: `Docs/researches/groups/group-007184-94f788b37b34_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-nm/wasm/linked.yaml`
Purpose: tests `llvm-nm` on a more fully linked wasm module, including POSIX `-P` output. Important symbols/configuration: exported function/global/table symbols, both default and POSIX output checked. Dependencies/integration: verifies symbol kind mapping for table exports as data-like `D`, plus size/address reporting in POSIX format. Risks/study notes: good coverage of wasm table handling, which differs from ELF/COFF intuition.
