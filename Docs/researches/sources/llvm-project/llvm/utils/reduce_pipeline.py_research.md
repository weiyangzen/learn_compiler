# Research: sources/llvm-project/llvm/utils/reduce_pipeline.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/reduce_pipeline.py`
- Purpose: automated reducer for crashing `opt` new-pass-manager pipelines.
- Important symbols/config: CLI options `--opt-binary`, `--passes`, `--input`, `--output`, `--dont-expand-passes`, `--dont-remove-empty-pm`; multi-step reduction algorithm using `pipeline.py`.
- Dependencies: local `pipeline` module, `subprocess`, `tempfile`, `shutil`.
- Integration role: debugging/minimization tool for pass pipeline crash reproducers.
- Risks: crash reproduction is detected by exact negative return code from the original failing run; non-crash failures are rejected in step 0. The script is top-level procedural code, not a reusable module.
- Study notes: reduction phases are: optional expansion via `-print-pipeline-passes`, confirm failure, split front/back with intermediate IR, trim suffix, then exhaustive single-pass removal sweeps.
