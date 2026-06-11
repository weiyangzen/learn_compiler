# Research: sources/llvm-project/llvm/utils/vscode/llvm/package.json

Source group: `group-007295-e00f64baf471`
Grouped report: `Docs/researches/groups/group-007295-e00f64baf471_research.md`

## `sources/llvm-project/llvm/utils/vscode/llvm/package.json`
- Purpose: VS Code extension manifest for LLVM/TableGen syntax support and `llvm-lit` task integration.
- Key symbols/config: language contributions for `.td` and `.ll`, grammar paths, `taskDefinitions` for `llvm-lit`, problem matchers `llvm-lit` and `llvm-filecheck`, scripts `vscode:prepublish` and `watch`.
- Dependencies/integration: `main` points to compiled `out/extension`; extension depends on `ms-vscode.cmake-tools` and expects a CMake build directory for task execution.
- Risks/study notes: activation event is broad (`onCommand:workbench.action.tasks.runTask`) rather than task-type specific; description/repository are placeholders, suggesting tooling/support rather than polished distribution.
