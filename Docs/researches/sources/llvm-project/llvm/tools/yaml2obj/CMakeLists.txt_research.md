# Research: sources/llvm-project/llvm/tools/yaml2obj/CMakeLists.txt

Source group: `group-007220-eb3ae5e955df`
Grouped report: `Docs/researches/groups/group-007220-eb3ae5e955df_research.md`

## `sources/llvm-project/llvm/tools/yaml2obj/CMakeLists.txt`
- Purpose: defines the `yaml2obj` utility target.
- Configuration: links `Object`, `ObjectYAML`, `ProfileData`, `Support`; builds from `yaml2obj.cpp` using `add_llvm_utility`.
- Integration role: exposes a test/support binary that converts YAML object descriptions into real binaries, commonly used in LLVM tests.
- Study note: linking `ObjectYAML` and `ProfileData` hints that supported YAML schemas cover general object formats plus profiling-related object content.
