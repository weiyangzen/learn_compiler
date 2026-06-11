# Research: sources/llvm-project/llvm/tools/llvm-config/llvm-config.cpp

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-config/llvm-config.cpp`
- Purpose: standalone configuration-reporting tool for external builds and LLVM’s own tooling.
- Important symbols/configuration: `LinkMode` enum (`Auto`, `Shared`, `Static`); `visitComponent()` and `computeLibsForComponents()` resolve component dependency closures; runtime path detection distinguishes development-tree vs installed layout.
- Dependencies: consumes generated `BuildVariables.inc`, `LibraryDependencies.inc`, and `ExtensionDependencies.inc`; uses filesystem/path APIs, host triple logic, and terminal coloring.
- Integration role: maps CLI options to path/flag/library outputs, computes library filenames across platforms, decides between monolithic dylib and per-component libs, and validates library existence before printing `--libs`, `--libfiles`, `--components`, `--shared-mode`, etc.
- Risks and study notes: component resolution is topological then reversed to produce linker order; Windows path normalization is threaded through many code paths; `--components` output can switch to `LLVM_DYLIB_COMPONENTS` when installed static archives are missing, so observed component lists may differ between build tree and install tree.
