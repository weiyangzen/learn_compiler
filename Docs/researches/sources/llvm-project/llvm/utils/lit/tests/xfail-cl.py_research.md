# Research: sources/llvm-project/llvm/utils/lit/tests/xfail-cl.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/xfail-cl.py`
- Purpose: verifies CLI and environment-based XFAIL overrides, exclusions, and precedence.
- Important symbols/config: `--xfail`, `--xfail-not`, `--exclude-xfail`, `LIT_XFAIL`, `LIT_XFAIL_NOT`; `CHECK-FILTER`, `CHECK-EXCLUDED`, and `CHECK-OVERRIDE` encode expected status transitions.
- Dependencies: `%{lit}`, `%{inputs}/xfail-cl`, environment variables, `FileCheck`.
- Integration role: protects lit’s external XFAIL selection/filtering path without requiring source test edits.
- Risks: matching uses explicit suite/test names, so renames in test data break expectations; DAG checks tolerate order but still lock exact status classes.
- Study notes: the key invariant is that `xfail-not` always wins over any positive XFAIL source, including mixed env and CLI input.
