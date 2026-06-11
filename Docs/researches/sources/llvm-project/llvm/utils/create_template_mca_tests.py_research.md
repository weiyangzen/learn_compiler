# Research: sources/llvm-project/llvm/utils/create_template_mca_tests.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/create_template_mca_tests.py`
Purpose: Scaffolds `llvm-mca` `.test` files from a tree of `.s` inputs by emitting one `RUN:` line per input file. Important knobs are `--triple`, `--cpu`, optional `--exclude`, and the `run_line_template`; integration is into LLVM’s test tree layout by writing output files mirroring the input directory structure. Risks: silently overwrites existing `.test` files and produces only the harness line, so human-authored checks still need to be added later.
