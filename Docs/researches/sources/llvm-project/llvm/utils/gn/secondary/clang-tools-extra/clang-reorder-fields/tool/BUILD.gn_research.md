# Research: sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-reorder-fields/tool/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang-tools-extra/clang-reorder-fields/tool/BUILD.gn`
Builds the `clang-reorder-fields` executable. It is the CLI wrapper over the refactoring library with frontend/rewrite/tooling integration. Study notes: likely sensitive to ABI/layout assumptions even though only source-level behavior is visible here.
