# Research: sources/llvm-project/llvm/utils/merge-json.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/merge-json.py`
- Purpose: merges multiple JSON files, intended for `compile_commands.json` style arrays.
- Important symbols/config: optional `-o`, positional `json_files`, dedup via `json.dumps(entry, sort_keys=True)`.
- Dependencies: `argparse`, `json`.
- Integration role: build-helper script for combining compilation databases.
- Risks: silently ignores unreadable or malformed files. `args.o` defaults to `None`, but the script always does `open(args.o, "w")`, so omitting `-o` will fail late. Dedup loses original ordering.
- Study notes: dedup is entry-wise structural, not keyed by file path or command.
