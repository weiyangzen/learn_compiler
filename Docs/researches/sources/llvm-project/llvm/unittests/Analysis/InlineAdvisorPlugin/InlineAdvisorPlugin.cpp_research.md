# Research: sources/llvm-project/llvm/unittests/Analysis/InlineAdvisorPlugin/InlineAdvisorPlugin.cpp

Source group: `group-007227-8756b69430ae`
Grouped report: `Docs/researches/groups/group-007227-8756b69430ae_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/InlineAdvisorPlugin/InlineAdvisorPlugin.cpp`
Purpose: implements a minimal new-pass-manager plugin that registers a custom inline advisor analysis backed by LLVM’s default advisor factory.

Important symbols/configuration:
- `DefaultAdvisorFactory(...)` returns `new DefaultInlineAdvisor(...)`.
- `getDefaultDynamicAdvisorPluginInfo()` returns `PassPluginLibraryInfo` with plugin name `DynamicDefaultAdvisor`.
- `PB.registerAnalysisRegistrationCallback(...)` installs `PluginInlineAdvisorAnalysis` into the `ModuleAnalysisManager`.
- `llvmGetPassPluginInfo()` is the exported weak C entrypoint required by the pass plugin ABI.

Dependencies:
- `llvm/Analysis/InlineAdvisor.h` for `InlineAdvisor`, `DefaultInlineAdvisor`, and `PluginInlineAdvisorAnalysis`.
- `PassBuilder` and `PassPlugin.h` for new-PM plugin registration.
- `FunctionAnalysisManager`, `Module`, `InlineParams`, `InlineContext` are part of the advisor factory signature.

Integration role:
- Serves as a reference/plugin fixture showing how dynamic advisor injection works for unit tests.
- Exercises the plugin ABI and analysis-registration pathway rather than custom advisor logic.

Risks:
- Uses raw `new`; ownership is presumably transferred to the surrounding analysis framework, so lifetime correctness depends on that API contract.
- No custom policy is added; failures here are likely plugin-registration/ABI failures, not advisor-algorithm failures.

Study notes:
- This is the smallest useful advisor plugin shape: factory function + analysis registration + `llvmGetPassPluginInfo`.
