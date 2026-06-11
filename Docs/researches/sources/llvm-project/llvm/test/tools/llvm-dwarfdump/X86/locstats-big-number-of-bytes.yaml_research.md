# Research: sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/locstats-big-number-of-bytes.yaml

Source group: `group-006999-181a144dc947`
Grouped report: `Docs/researches/groups/group-006999-181a144dc947_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwarfdump/X86/locstats-big-number-of-bytes.yaml`
Purpose: tests `--statistics` with a very large but non-overflowing sum of parent-scope bytes. Important configuration is two huge subprogram scopes with `DW_AT_high_pc = 0xFFFFFFFF` and identical variable location lists, leading to expected sum `8589934590`. Dependencies are `yaml2obj`, `.debug_loc`, `.debug_ranges`, and dwarfdump statistics code. Integration role is uint64 aggregation coverage in location statistics. Risk: tied to current JSON field names and stats version.
