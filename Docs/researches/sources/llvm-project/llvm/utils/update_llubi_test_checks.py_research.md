# Research: sources/llvm-project/llvm/utils/update_llubi_test_checks.py

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/update_llubi_test_checks.py`
- Purpose: simpler updater for `llubi` tests; runs one tool invocation and emits linear `CHECK`/`CHECK-NEXT` lines for the whole output.
- Key symbols/config: local `invoke_tool`, `update_test`, `--llubi-binary`; supports `not llubi ... | FileCheck ...` by disabling return-code checking.
- Dependencies/integration: uses `UpdateTestChecks.common` substitutions helpers and `common.itertests`; shells out with `subprocess.run(..., shell=True)` and stdin from the test file.
- Risks/study notes: only the first RUN line is processed; `--tool` exists in argparse but is not honored in filtering logic; whole-output matching is coarse and can create fragile tests.
