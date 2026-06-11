# Research: sources/perfetto/python/tools/code_format_utils.py

Source group: `group-007481-30638ebdba30`
Grouped report: `Docs/researches/groups/group-007481-30638ebdba30_research.md`

## `sources/perfetto/python/tools/code_format_utils.py`
Purpose: shared formatter framework for changed-file discovery, CLI parsing, filtering, and subprocess execution.

Important symbols/configuration: `ROOT_DIR` anchors repo-relative path handling. `CodeFormatterBase` defines `create_argparser`, extension filtering, `build_file_list` (`--all`, explicit files, or diff vs upstream), and `check_call`. `run_code_formatters()` normalizes file paths, applies `--skip`, and runs formatters sequentially.

Dependencies/integration: foundation for every `code_format_*` script.

Risks/study notes: `exts=[]` in `__init__` is a mutable default, though subclasses immediately pass explicit lists. Changed-file mode relies on Git upstream discovery and falls back to `origin/main`.
