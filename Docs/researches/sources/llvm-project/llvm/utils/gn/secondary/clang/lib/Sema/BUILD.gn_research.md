# Research: sources/llvm-project/llvm/utils/gn/secondary/clang/lib/Sema/BUILD.gn

Source group: `group-007287-6f405422c993`
Grouped report: `Docs/researches/groups/group-007287-6f405422c993_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/clang/lib/Sema/BUILD.gn`
Builds `clangSema`, one of the largest semantic-analysis libraries in Clang, and generates `OpenCLBuiltins`. The sources span attribute handling, overload resolution, templates, language-specific semantic passes, diagnostics, code completion, and target-specific semantic checks; many generated attribute/builtin tables feed it. Risk is very high due to breadth, generated metadata reliance, and language/target variability.
