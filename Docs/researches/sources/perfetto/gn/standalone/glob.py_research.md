# Research: sources/perfetto/gn/standalone/glob.py

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/glob.py`
- Small GN helper that walks `--root` with `os.walk`, filters files via repeated `--filter` `fnmatch` patterns, prunes directories listed in `--exclude`, and optionally emits a make-style depfile header via `--deps`. `make_parent_dirs` ensures `--output` parent directories exist.
- Integration is limited to GN `action`-style inputs, explicitly not source globbing for targets because untracked files can perturb builds. Risks: filter matching uses full discovered path, exclude checks use relative subdir paths, and output file is not explicitly closed when not stdout.
