# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/quality/gen_decision_forest.gni

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clangd/quality/gen_decision_forest.gni`
Defines a reusable template that code-generates C++ decision-forest sources from `features.json` and `forest.json`, then wraps them in a `source_set`. Important details are `CompletionModelCodegen.py`, generated `.cpp/.h`, and the warning suppression `-Wno-unused-label`. Risk is generated-model reproducibility and build diagnostics being hidden.
