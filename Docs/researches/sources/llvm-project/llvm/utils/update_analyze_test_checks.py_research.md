# Research: sources/llvm-project/llvm/utils/update_analyze_test_checks.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/update_analyze_test_checks.py`
- Purpose: regenerates FileCheck assertions for `opt` analysis tests by re-running the tool and synthesizing checks from analysis output.
- Key symbols/config: parses RUN lines into `(check_prefixes, opt_args)`; uses `common.FunctionTestBuilder`; `regex_map` selects among normal analysis output, loop-pass debug output, and VPlan output; `common.add_analyze_checks()` inserts the checks back into the file.
- Dependencies / risks / study notes: depends on `UpdateTestChecks.common` and an `opt` binary; output detection is heuristic substring splitting; VPlan intentionally disables body scrubbing to preserve alignment; this is maintenance tooling, so breakage usually follows output-format drift.
