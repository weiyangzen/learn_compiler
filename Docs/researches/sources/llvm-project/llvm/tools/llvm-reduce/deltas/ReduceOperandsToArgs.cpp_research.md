# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsToArgs.cpp

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/ReduceOperandsToArgs.cpp`
Transforms selected instruction operands into new function parameters by cloning functions with expanded signatures, substituting uses in the clone, and rewriting direct callsites. Important helpers are `canReduceUse`, `replaceFunctionCalls`, and `substituteOperandWithArgument`; it also tries to translate equivalent instruction metadata into parameter attributes. Dependencies include cloning utilities, operand bundle preservation, and `Utils::getDefaultValue`. Risks are ABI breakage, intentionally ignored indirect/mismatched call complexities, and broad signature churn across the module.
