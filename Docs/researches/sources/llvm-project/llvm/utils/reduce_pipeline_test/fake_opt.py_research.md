# Research: sources/llvm-project/llvm/utils/reduce_pipeline_test/fake_opt.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/reduce_pipeline_test/fake_opt.py`
- Purpose: fake `opt` used to test `reduce_pipeline.py` deterministically.
- Important symbols/config: supports `-passes`, `-print-pipeline-passes`, `-crash-seq`, `-o`; expands `EXPAND_a_to_f`, copies input to output, SIGKILLs itself when required pass sequence occurs.
- Dependencies: `argparse`, `os`, `shutil`, `signal`.
- Integration role: stable test double for pipeline-reduction logic.
- Risks: parser for `-passes`/`-crash-seq` is simplistic and mirrors only the features needed by the tests.
- Study notes: it treats nested pass-manager parentheses as structure delimiters but only matches pass names in order.
