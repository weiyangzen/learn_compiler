# Research: sources/llvm-project/llvm/utils/mlgo-utils/IR2Vec/generateTriplets.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/IR2Vec/generateTriplets.py`
- Purpose: generates IR2Vec/MIR2Vec triplet corpora plus `entity2id.txt`, `relation2id.txt`, and `train2id.txt`.
- Important symbols/config: `OPT_LEVELS`, `DEFAULT_MAX_WORKERS`, `TripletResult`, `IR2VecTripletGenerator`, modes `llvm`/`mir`, parallel file processing via `ThreadPoolExecutor`.
- Dependencies: `opt`, `llvm-ir2vec`, filesystem, `subprocess`, `pathlib`, logging.
- Integration role: data-preparation utility for MLGO/IR2Vec workflows using LLVM artifacts.
- Risks: `_parse_triplet_output` trusts `MAX_RELATION=` format and uses `int(...)` without validation. In MIR mode, `_generate_entity2id` rereads the file list and uses the first file as target proxy. Failed subprocesses are largely squashed into empty outputs, which can hide systemic issues.
- Study notes: deduplication is set-based at the triplet-string level; relation IDs differ by mode, with LLVM reserving `Type=0` and MIR starting `Next=0`.
