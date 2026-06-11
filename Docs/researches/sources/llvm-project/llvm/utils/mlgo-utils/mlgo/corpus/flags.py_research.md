# Research: sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/flags.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/mlgo-utils/mlgo/corpus/flags.py`
- Purpose: shared argparse helper for verbosity flags.
- Important symbols/config: `add_verbosity_arguments`, `--verbosity` with choices `DEBUG|INFO|WARNING|ERROR`.
- Dependencies: `argparse.ArgumentParser`.
- Integration role: keeps CLI wrappers consistent.
- Risks: returns strings, leaving consumers to pass them to `logging.basicConfig(level=...)`; that works, but callers assume Python logging accepts the raw string.
- Study notes: default is `INFO`.
