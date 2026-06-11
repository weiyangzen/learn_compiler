# Research: sources/llvm-project/llvm/utils/lit/lit/llvm/config.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/llvm/config.py`
Large LLVM-centric config helper that enriches `TestingConfig` with platform features, tool substitutions, PATH/lib-path setup, Clang/LLD helpers, and environment scrubbing. Important APIs: `with_environment`, `use_default_substitutions`, `use_llvm_tool`, `clang_setup/use_clang`, `use_lld`, `add_tool_substitutions`, and feature probes like `clang_has_bounds_safety`; it depends on `lit.util`, `ToolSubst`, `FindTool`, and many config attributes set by CMake/site configs. Risks: strong coupling to host platform/toolchain layout and lots of string-based feature/substitution conventions.
