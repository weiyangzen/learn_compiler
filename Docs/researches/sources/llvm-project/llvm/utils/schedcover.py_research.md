# Research: sources/llvm-project/llvm/utils/schedcover.py

Source group: `group-007294-f01713591cf4`
Grouped report: `Docs/researches/groups/group-007294-f01713591cf4_research.md`

## `sources/llvm-project/llvm/utils/schedcover.py`
- Purpose: converts `llvm-tblgen --gen-subtarget --debug-only=subtarget-emitter` output into a CSV-like coverage table of instruction scheduling resources per model.
- Key symbols/config: global `table`, `models`, and optional regex `filt`; `machineModelCover()` matches five scheduling-related line shapes and records defaults, processor-specific mappings, and itineraries; `display()` orders `itinerary` and `default` first.
- Dependencies / risks / study notes: line-format regexes are tightly coupled to a specific debug stream; uses global mutable state and Python-2-style top-level execution; helpful as a postprocessing tool for schedule-model auditing, not as stable library code.
