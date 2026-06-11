# Research: sources/llvm-project/llvm/test/TableGen/lit.local.cfg

Source group: `group-006992-0782db8adfa4`
Grouped report: `Docs/researches/groups/group-006992-0782db8adfa4_research.md`

## `sources/llvm-project/llvm/test/TableGen/lit.local.cfg`
Local Lit configuration for the TableGen test directory. It sets `.td` suffix discovery, excludes helper dirs, and uses Python `ShTest` on AIX because system `diff` lacks `--strip-trailing-cr`. Integration role is test-runner portability, not TableGen semantics.
