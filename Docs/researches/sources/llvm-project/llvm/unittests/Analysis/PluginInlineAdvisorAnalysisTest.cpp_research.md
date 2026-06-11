# Research: sources/llvm-project/llvm/unittests/Analysis/PluginInlineAdvisorAnalysisTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/PluginInlineAdvisorAnalysisTest.cpp`
- Purpose: tests plugin-based and programmatic customization of LLVM’s inline advisor.
- Important symbols: `libPath()` resolves the shared library next to the test binary; `FooOnlyInlineAdvisor` overrides `InlineAdvisor::getAdviceImpl`; `fooOnlyFactory` is wrapped by `PluginInlineAdvisorAnalysis`. `CompilerInstance` wires `PassBuilder`, analysis managers, and `ModuleInlinerPass`.
- Dependencies/configuration: depends on pass-plugin loading (`PassPlugin::Load`), `LLVM_PLUGIN_EXT`, `LLVM_ENABLE_PLUGINS`, call graph inspection, and the new pass manager setup/cross-registration sequence.
- Integration role: validates two extension mechanisms: dynamic plugins that should behave identically to the default advisor, and custom in-process advisor factories that alter inlining policy.
- Risks: plugin test depends on runtime shared-library discovery relative to the executable path; failures can be environmental rather than semantic. `FooOnlyInlineAdvisor` dereferences `CB.getCalledFunction()` directly, so the test corpus assumes direct calls only.
- Study notes: the custom-advisor test’s final invariant is simple but meaningful: after inlining, remaining call graph edges must never target `"foo"`, proving advisor decisions actually affected the inliner.
