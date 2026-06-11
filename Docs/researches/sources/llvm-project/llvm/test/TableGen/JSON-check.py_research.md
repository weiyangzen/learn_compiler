# Research: sources/llvm-project/llvm/test/TableGen/JSON-check.py

Source group: `group-006991-68423cbea2bd`
Grouped report: `Docs/researches/groups/group-006991-68423cbea2bd_research.md`

## `sources/llvm-project/llvm/test/TableGen/JSON-check.py`
Purpose: helper script for JSON dump tests. Important logic: reads JSON from stdin, scans a test file for `CHECK:` expressions, `eval`s them against `data`, and reports line-oriented failures/exceptions; dependencies are Python stdlib `json`, `traceback`, and test-file layout. Integration role: provides a lightweight assertion runner for `-dump-json` tests instead of FileCheck. Risk/study note: it intentionally uses `eval`, acceptable in trusted test inputs but not reusable as general tooling.
