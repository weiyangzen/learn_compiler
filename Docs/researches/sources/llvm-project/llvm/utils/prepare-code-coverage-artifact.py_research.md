# Research: sources/llvm-project/llvm/utils/prepare-code-coverage-artifact.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/prepare-code-coverage-artifact.py`
- Purpose: merges raw profiling data and generates HTML/text coverage reports with `llvm-profdata` and `llvm-cov`.
- Important symbols/config: `merge_raw_profiles`, `prepare_html_report`, `prepare_html_reports`; options `--only-merge`, `--preserve-profiles`, `--use-existing-profdata`, `--unified-report`, `--restrict`, `--compilation-dir`.
- Dependencies: `glob`, filesystem, `subprocess`, LLVM host tools `llvm-profdata` and `llvm-cov`.
- Integration role: CI/build artifact preparation helper for source coverage.
- Risks: positional-argument ordering around `--restrict` is documented as fragile. Script aborts if no binaries are supplied even when only merging profiles might otherwise be useful.
- Study notes: when generating multi-binary unified reports, the first binary is passed positionally and the rest via repeated `-object`.
