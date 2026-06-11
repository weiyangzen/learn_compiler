# Research: sources/llvm-project/llvm/utils/update_mir_test_checks.py

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/update_mir_test_checks.py`
- Purpose: updates MIR test `FileCheck` bodies by running `llc` in MIR mode and emitting full-function MIR assertions.
- Key symbols/config: `LLC` callable wrapper, `build_run_list`, `update_test_file`, `--print-fixed-stack`; triple comes from IR or RUN-line flags.
- Dependencies/integration: relies on `UpdateTestChecks.common` and `UpdateTestChecks.mir`; `mir.add_mir_checks` performs the final rewrite.
- Risks/study notes: only `llc` RUN lines are supported; shared prefixes are sorted to prefer reuse, but prefix collisions still matter; no output is generated if both IR and RUN lines lack triple information.
