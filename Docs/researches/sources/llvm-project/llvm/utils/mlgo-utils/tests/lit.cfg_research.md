# Research: sources/llvm-project/llvm/utils/mlgo-utils/tests/lit.cfg

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/tests/lit.cfg`
- Purpose: lit configuration for `mlgo-utils` tests.
- Important symbols/config: suite name `mlgo-utils`, `ShTest(execute_external=False)`, suffixes `.py` and `.test`, `PYTHONPATH` injection pointing at `utils/mlgo-utils`, tool substitutions for `split-file`, `yaml2obj`, `llvm-objcopy`, and `%scripts_dir`.
- Dependencies: `lit.formats`, `lit.llvm.llvm_config`, source/object roots from site config.
- Integration role: makes the Python package importable from the source tree and exposes required LLVM tools to tests.
- Risks: depends on source-tree layout and `llvm_config.use_llvm_tool` success.
- Study notes: `config.test_exec_root = config.obj_root`, so tests execute relative to the build tree.
