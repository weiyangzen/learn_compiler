# Research: sources/perfetto/python/tools/code_format_python.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_python.py`
Purpose: Python source formatter wrapper using `yapf`.

Important symbols/configuration: `IGNORE_PATHS` skips generated protos and Chrome stdlib copies. `is_python_exec_script()` lets extensionless Python tools under `tools/` or `contrib/rust-sdk/tools/` be formatted. `Yapf.run_formatter()` selects `.venv/bin/yapf` or Windows equivalent.

Dependencies/integration: depends on local virtualenv layout and shared formatter base.

Risks/study notes: extensionless script detection reads the first line and only recognizes `#!/usr/bin/env python...`. Ignore paths are prefix-based.
