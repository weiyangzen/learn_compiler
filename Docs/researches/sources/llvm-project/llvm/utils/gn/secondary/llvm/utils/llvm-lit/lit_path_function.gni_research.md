# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/llvm-lit/lit_path_function.gni

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/utils/llvm-lit/lit_path_function.gni`
Defines a Python snippet string `lit_path_function` that maps paths relative to `__file__` to absolute paths. Role is injected into generated `llvm-lit`. Risk/study: tiny but important because config-map path normalization depends on it.
