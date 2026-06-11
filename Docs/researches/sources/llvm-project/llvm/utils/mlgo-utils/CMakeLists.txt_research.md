# Research: sources/llvm-project/llvm/utils/mlgo-utils/CMakeLists.txt

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/CMakeLists.txt`
- Purpose: defines lit-based tests for `mlgo-utils`.
- Important symbols/config: `configure_lit_site_cfg`, `add_lit_testsuite(check-mlgo-utils ...)`, dependencies on `FileCheck`, `not`, `count`, `split-file`, `yaml2obj`, `llvm-objcopy`.
- Dependencies: lit infrastructure and listed LLVM tools.
- Integration role: wires the Python package/tests into the LLVM test suite.
- Risks: test suite only exists when `LLVM_INCLUDE_TESTS` is enabled.
- Study notes: tests execute from the binary dir but source from the configured current binary tree.
