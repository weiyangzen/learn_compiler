# Research: sources/llvm-project/llvm/tools/llvm-cov/CoverageViewOptions.h

Source group: `group-007199-0f29a9105884`
Grouped report: `Docs/researches/groups/group-007199-0f29a9105884_research.md`

## `sources/llvm-project/llvm/tools/llvm-cov/CoverageViewOptions.h`
- Purpose: option bundle that drives rendering/export behavior across text, HTML, and LCOV modes.
- Important symbols/configuration: enums `OutputFormat` and `BranchOutputType`; many booleans for line/region/branch/MC/DC/detail toggles; output-directory, demangler options, threading, path base, and watermark thresholds; helper methods like `colored_ostream()`, `hasOutputDirectory()`, and `getLLVMVersionString()`.
- Dependencies: includes `RenderingSupport.h` and LLVM config macros for version strings.
- Integration role: populated by `CodeCoverageTool` then passed through reporting/export/printing layers.
- Risks and study notes: this struct is effectively the contract between CLI parsing and all backends; many fields have no in-struct defaults, so callers must initialize carefully before use.
