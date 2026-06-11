# Research: sources/systemtap/testsuite/systemtap.base/global_var_main.c

Source group: `group-007667-467508a2a240`
Grouped report: `Docs/researches/groups/group-007667-467508a2a240_research.md`

## `sources/systemtap/testsuite/systemtap.base/global_var_main.c`
- Main TU for global-variable disambiguation tests.
- Important symbols: global `value = 42`, extern setters/getters, `compare_value`, `calculate_value`, and local shadowing `int value;` in `main`.
- Integration role: exercises distinction between file-local statics in other TUs, a global with the same name, and a local shadowing variable.
- Risks/study notes: return logic is inverted on purpose; success is probably “not equal”.
