# Research: sources/llvm-project/llvm/utils/vscode/llvm/src/litTaskProvider.ts

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/vscode/llvm/src/litTaskProvider.ts`
- Purpose: provides VS Code tasks that run `llvm-lit` on the current file or current directory.
- Key symbols/config: `LITTaskDefinition`, `LITTaskProvider.LITType`, platform-specific command selection (`py -3 ... llvm-lit.py` on Windows, `python3 .../bin/llvm-lit` elsewhere), `provideTasks`, `resolveTask`, `getLITTasks`.
- Dependencies/integration: depends on `vscode`, `fs`, and the `cmake.buildDirectory` workspace setting; problem matchers are `"$llvm-lit"` and `"$llvm-filecheck"`.
- Risks/study notes: `resolveTask` mutates `this.args` by aliasing then pushing, so repeated resolutions can accumulate `${file}`/`${fileDirname}`; behavior assumes CMake Tools layout and existence checks only the build directory, not the lit executable.
