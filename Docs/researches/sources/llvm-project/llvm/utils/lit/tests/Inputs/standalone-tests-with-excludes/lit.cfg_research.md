# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/standalone-tests-with-excludes/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/standalone-tests-with-excludes/lit.cfg`
Enables `config.standalone_tests = True` but also sets `config.excludes = [".test"]`. Integration role is negative coverage: lit should reject standalone suites that also use discovery-time excludes. No other logic.
