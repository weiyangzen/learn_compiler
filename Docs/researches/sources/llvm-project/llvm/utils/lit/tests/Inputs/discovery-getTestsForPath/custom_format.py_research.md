# Research: sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery-getTestsForPath/custom_format.py

Source group: `group-007291-f6d3aaba0251`
Grouped report: `Docs/researches/groups/group-007291-f6d3aaba0251_research.md`

## `sources/llvm-project/llvm/utils/lit/tests/Inputs/discovery-getTestsForPath/custom_format.py`
Custom format overriding `getTestsForPath()` to synthesize two generated test files (`one.test`, `two.test`) under the exec path and yield them as `lit.Test.Test` instances. Integration role: verifies discovery honors custom per-path expansion instead of plain file mapping. Risk: the method writes files during discovery.
