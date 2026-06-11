# Research: sources/lttng-tools/tests/unit/test_utils_expand_path.cpp

Source group: `group-007348-a0f9ad5e5862`
Grouped report: `Docs/researches/groups/group-007348-a0f9ad5e5862_research.md`

## `sources/lttng-tools/tests/unit/test_utils_expand_path.cpp`
- Purpose: validates path expansion/canonicalization, including relative segments and symlink traversal.
- Important symbols: `utils_expand_path()`, generated `valid_tests_expected_results`, symlink test tree builders/cleanup helpers.
- Dependencies: `realpath`, `mkdtemp`, `mkdir`, `symlink`, `unlink`, `rmdir`, path/common utils.
- Integration role: protects filesystem path normalization behavior used by CLI/configuration code.
- Risks/study notes: the test fabricates a symlink-rich tree under `/tmp` and compares suffixes relative to the resolved root. It intentionally distinguishes cases returning `""` vs `"/"` depending on input shape.
