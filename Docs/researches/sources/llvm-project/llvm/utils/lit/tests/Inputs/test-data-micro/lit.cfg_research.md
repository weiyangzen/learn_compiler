# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data-micro/lit.cfg

Source group: `group-007292-ceb300649d5e`
Grouped report: `Docs/researches/groups/group-007292-ceb300649d5e_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/test-data-micro/lit.cfg`
Adds the local directory to `site` import paths, imports `dummy_format`, and uses `DummyFormat()` for `.ini` files. It sets roots to `None` and `target_triple = None`. Integration role is plugging the custom format into lit’s discovery/execution flow.
