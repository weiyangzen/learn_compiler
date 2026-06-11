# Research: sources/lttng-tools/src/common/path.cpp

Source group: `group-007335-b064c5ad3fba`
Grouped report: `Docs/researches/groups/group-007335-b064c5ad3fba_research.md`

## `sources/lttng-tools/src/common/path.cpp`
- Purpose: path normalization helpers that go beyond `realpath(3)` by partially resolving existing prefixes and normalizing `//`, `.` and `..` even when the full path does not yet exist.
- Important symbols: `utils_partial_realpath()`, internal `expand_double_slashes_dot_and_dotdot()`, `_utils_expand_path()`, and public wrappers `utils_expand_path()` / `utils_expand_path_keep_symlink()`.
- Dependencies: `common/common.hpp`, `common/macros.hpp`, `common/path.hpp`, libc path/file APIs, `LTTNG_PATH_MAX`, and LTTng string helpers.
- Integration role: supports filesystem-facing code that needs deterministic absolute/canonicalized paths before creation time, which matters for session output paths and directory management.
- Risks/study notes: allocation and fixed-size-path handling are pervasive, so truncation checks are important here; only `ENOENT` is tolerated during partial resolution; the `keep_symlink` parameter name is easy to misread because the `true` branch actually calls `utils_partial_realpath()` and therefore resolves symlinks in the existing prefix.
