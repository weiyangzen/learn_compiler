# Research: sources/llvm-project/llvm/utils/llvm-lit/llvm-lit.in

Source group: `group-007293-f162c2e81485`
Grouped report: `Docs/researches/groups/group-007293-f162c2e81485_research.md`

## `sources/llvm-project/llvm/utils/llvm-lit/llvm-lit.in`
- Purpose: configured Python launcher for lit with built-in config remapping and parameters.
- Important symbols/config: `config_map`, `map_config`, `builtin_parameters`, injected `@LLVM_LIT_CONFIG_MAP@`, `llvm_source_root`, optional `use_normalized_slashes`, and `lit.main.main`.
- Dependencies: `os`, `sys`, `lit.util`; relies on a configured `path(...)` helper inserted via `LLVM_LIT_PATH_FUNCTION`.
- Integration role: runtime adapter between build-tree layout and the `lit` package, ensuring tests discover site configs and default parameters like `build_mode`.
- Risks: `path` is not defined in this template itself, only through injected config text; breakage in template expansion would make the launcher invalid.
- Study notes: launcher prepends `llvm/utils/lit` to `sys.path` instead of requiring an installed `lit` package.
