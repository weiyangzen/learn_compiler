# Research: sources/llvm-project/llvm/unittests/Analysis/PluginInlineOrderAnalysisTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/PluginInlineOrderAnalysisTest.cpp`
- Purpose: tests custom inline-order plugin loading rather than advisor policy.
- Important symbols: `libPath`, `CompilerInstance`, and the same pass-manager/inliner wiring as the advisor test; the loaded plugin is expected to alter candidate ordering so calls involving `"foo"` survive.
- Dependencies/configuration: requires plugin support (`LLVM_ENABLE_PLUGINS`) and runtime discovery of `InlineOrderPlugin` shared object.
- Integration role: covers the second inlining extension point, where the inliner’s worklist/order can be replaced without replacing the advisor itself.
- Risks: like the advisor plugin test, it is environment-sensitive. The assertion is indirect: it only checks that some call graph edge to `"foo"` remains, so it proves non-inlining of `"foo"` but not full ordering details.
- Study notes: compare this with the advisor test: same driver, different extension seam. It is useful for locating where LLVM separates “should inline?” from “which call should be considered next?”.
