# Research: sources/llvm-project/llvm/utils/llvm-locstats/llvm-locstats.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-locstats/llvm-locstats.py`
- Purpose: post-processes `llvm-dwarfdump --statistics` JSON into console summaries or matplotlib plots for debug-location coverage.
- Important symbols/config: `TAINT_VALUE`, `LocationStats`, `coverage_buckets`, `parse_locstats`, `verify_program_inputs`; flags select locals vs params, ignore entry values, plotting, and comparison mode.
- Dependencies: `llvm-dwarfdump` executable located beside the script, `json.loads`, `subprocess.Popen`, optional `matplotlib`.
- Integration role: analysis/reporting frontend over DWARF statistics produced by LLVM tooling.
- Risks: percentage calculations use `ceil(self.scope_bytes_covered * 100.0) / self.scope_bytes`, which rounds before division rather than after final percentage computation. Error handling around subprocess failures is mostly TODOs. The tool assumes exact JSON key strings from `llvm-dwarfdump`, so schema drift will break it.
- Study notes: `ignore_debug_entry_values` changes both the numerator bytes and the bucket key names it reads from JSON; comparison mode only plots and does not print tabular diffs.
