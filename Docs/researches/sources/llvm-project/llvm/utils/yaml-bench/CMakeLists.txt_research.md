# Research: sources/llvm-project/llvm/utils/yaml-bench/CMakeLists.txt

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/yaml-bench/CMakeLists.txt`
- Purpose: declares the `yaml-bench` LLVM utility target.
- Key symbols/config: `add_llvm_utility(yaml-bench YAMLBench.cpp)` and `target_link_libraries(... LLVMSupport)`.
- Dependencies/integration: builds a standalone support-library-based utility inside LLVM’s CMake system.
- Risks/study notes: no extra compile options or tests shown; behavior is entirely in `YAMLBench.cpp`.
