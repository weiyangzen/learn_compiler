# Research: sources/llvm-project/llvm/utils/mlgo-utils/extract_ir.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/extract_ir.py`
- Purpose: CLI entrypoint for extracting embedded bitcode/command lines into an MLGO corpus.
- Important symbols/config: accepts `--input`, `--input_type`, `--output_dir`, `--thinlto_build`, section-name overrides, and delegates to `extract_ir_lib`.
- Dependencies: `mlgo.corpus.extract_ir_lib`, shared flags.
- Integration role: repository-level wrapper for the packaged module implementation.
- Risks: duplicates library-fronting logic, so keeping this and the module version in sync matters.
- Study notes: local ThinLTO is special-cased to allow `--input` omission.
