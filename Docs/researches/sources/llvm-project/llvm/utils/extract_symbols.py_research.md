# Research: sources/llvm-project/llvm/utils/extract_symbols.py

Source group: `group-007286-4193c8f13c0f`
Grouped report: `Docs/researches/groups/group-007286-4193c8f13c0f_research.md`

## `sources/llvm-project/llvm/utils/extract_symbols.py`
Purpose: Builds a pruned export-symbol list for DLLs/executables by inspecting library/object symbol tables and applying ABI-specific heuristics. Important symbols are `nm_get_symbols`, `readobj_is_32bit_windows`, `should_keep_microsoft_symbol`, `should_keep_itanium_symbol`, the mangling parsers, and the parallel `extract_symbols` worker; integration depends on `llvm-nm`, `llvm-readobj`, target mangling choice, and later consumption by linker export-list generation. Risks are mostly heuristic: mangling parsers are intentionally partial, false positives/negatives can alter exported ABI, and tool paths are only validated if explicitly supplied.
