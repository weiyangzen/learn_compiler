# Research: sources/perfetto/tools/run_buildtools_binary.py

Source group: `group-007571-e8e01983b5e9`
Grouped report: `Docs/researches/groups/group-007571-e8e01983b5e9_research.md`

## `sources/perfetto/tools/run_buildtools_binary.py`
- Purpose: cross-platform Python wrapper to run repo-pinned build tools like `gn` and `ninja`.
- Important symbols/config: platform mapping to `win/mac/freebsd64/linux64`; prefers `third_party/<cmd>/<cmd>` before `buildtools/<os>/<cmd>`; FreeBSD can fall back to `PATH`.
- Dependencies/integration: used by higher-level scripts such as `gn_utils._tool_path()` to decouple callers from per-OS binary paths.
- Risks/study notes: if neither path exists on non-FreeBSD, `os.execl`/`subprocess.call` will fail late; on Windows it exits from inside `run_buildtools_binary`, unlike POSIX path replacement.
