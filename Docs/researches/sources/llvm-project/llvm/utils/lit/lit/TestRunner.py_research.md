# Research: sources/llvm-project/llvm/utils/lit/lit/TestRunner.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/lit/TestRunner.py`
Core shell-test engine: parses integrated test directives, expands substitutions, executes RUN pipelines via internal shell or external script, applies retries/update hooks, and emits `lit.Test.Result` logs. Key pieces are `TimeoutHelper`, `_executeShCmd`, `executeScriptInternal/executeScript`, directive classes (`CommandDirective`, `SubstDirective`), `IntegratedTestKeywordParser`, and `executeShTest`; it depends on `ShUtil`, `ShellEnvironment`, `InprocBuiltins`, `BooleanExpression`, and `lit.util`. Risks/study notes: very stateful flow, Windows/Unix divergence, recursive substitution corner cases, and updater/retry interactions are the main behavior hotspots.
