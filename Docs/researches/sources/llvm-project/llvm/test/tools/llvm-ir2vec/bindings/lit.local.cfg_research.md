# Research: sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/lit.local.cfg

Source group: `group-007003-966ce0bcd79e`
Grouped report: `Docs/researches/groups/group-007003-966ce0bcd79e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-ir2vec/bindings/lit.local.cfg`
Purpose: lit gate/config for Python binding tests. It disables the subtree unless `config.llvm_ir2vec_test_python_bindings` is enabled, otherwise installs `%python` and `%ir2vec_python_dir` substitutions and limits suffixes to `.py`. Integration role: prevents accidental execution where bindings are unavailable and makes tests interpreter-agnostic by using `sys.executable`. Risk/study note: all binding tests depend on this config for environment correctness.
