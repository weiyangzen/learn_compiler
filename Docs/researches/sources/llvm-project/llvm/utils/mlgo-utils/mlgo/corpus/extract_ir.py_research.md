# Research: sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/extract_ir.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/extract_ir.py`
- Purpose: packaged CLI entrypoint for IR extraction, mirroring the top-level wrapper.
- Important symbols/config: same option surface as `utils/mlgo-utils/extract_ir.py`.
- Dependencies: `extract_ir_lib`, shared verbosity flags.
- Integration role: console-script target `extract_ir`.
- Risks: duplicated entrypoint logic.
- Study notes: most substantive behavior is in `extract_ir_lib.py`.
