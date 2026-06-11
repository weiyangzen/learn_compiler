# Research: sources/llvm-project/llvm/utils/llvm-mca-compare.py

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-mca-compare.py`
- Purpose: compares JSON output from `llvm-mca` across one or more input files, printing tables or generating plots.
- Important symbols/config: `Summary`, `run_llvm_mca_tool`, `console_print_results`, `draw_plot_files_summary`, `draw_plot_resource_pressure`; required `--llvm-mca-binary`, optional forwarded `--args`, `-plot`, and `-plot-resource-pressure`.
- Dependencies: `llvm-mca -json`, `json.loads`, `subprocess.Popen`, optional `termtables`, optional `matplotlib`.
- Integration role: convenience analysis script for microarchitecture simulation comparisons.
- Risks: command construction uses `split(" ")`, so quoted forwarded args/path components with spaces will break. It assumes uniform iteration counts/resources across files. Error handling is broad and exits on malformed JSON.
- Study notes: resource pressure is extracted only from `InstructionIndex == code_region_instructions_len`, meaning per-iteration totals, not per-instruction rows.
