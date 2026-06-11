# Research: sources/llvm-project/llvm/test/tools/UpdateTestChecks/lit.local.cfg

Source group: `group-006994-029c6c52739a`
Grouped report: `Docs/researches/groups/group-006994-029c6c52739a_research.md`

## `sources/llvm-project/llvm/test/tools/UpdateTestChecks/lit.local.cfg`
Purpose: local lit config for tests of the update-test-check scripts themselves. Important symbols/config: defines `add_update_script_substitution`, forces `ShTest(execute_external=False)`, restricts suffixes to `.test`, conditionally detects `llc`, `opt`, `llvm-mca`, `split-file`, and `llvm-mc` in `config.llvm_tools_dir`, adds feature flags like `llc-binary`/`opt-binary`, and injects `%update_*` substitutions with `--version=1` defaults. Dependencies/integration: ties script tests to the actual built tool binaries and the Python update scripts under `utils/`. Risks/study notes: heavy reliance on filesystem presence means misbuilt tool directories quietly change supported coverage.
