# Research: sources/mold/third-party/zstd/tests/regression/test.c

Source group: `group-007454-8c1589769135`
Grouped report: `Docs/researches/groups/group-007454-8c1589769135_research.md`

## `sources/mold/third-party/zstd/tests/regression/test.c`
Purpose: command-line regression runner that validates names, initializes data, executes the full method/data/config matrix, records results, and optionally diffs against a baseline.

- Parses required `--cache`, `--output`, `--zstd` plus optional `--config`, `--data`, `--method`, and `--diff` using `getopt_long`.
- `are_names_bad()` enforces CSV-safety by rejecting commas in names and computes `g_max_name_len` for aligned output formatting.
- `run_all()` is the main orchestrator: it iterates `methods[]`, `data[]`, and `configs[]`, creates one method state per `(method, datum)`, applies config-level and method-level skipping, then writes either compressed size or an error string.
- `diff_results()` reuses `data_buffer_read()` / `data_buffer_compare()` for exact-file baseline comparison.
- Dependencies: `config`, `data`, `method`, and indirectly `result`.
- Integration role: top-level executable for the regression subsystem.
- Risks: output is CSV-like but padded with spaces, so downstream consumers must tolerate aligned text rather than strict minimal CSV. Name validation only checks commas, not newlines or other awkward characters.
- Study notes: the harness prints results progressively to both stderr and the output file via `tprintf`, which helps long-running jobs surface partial progress.
