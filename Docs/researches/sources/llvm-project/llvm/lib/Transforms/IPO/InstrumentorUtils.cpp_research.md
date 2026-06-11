# Research: sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorUtils.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorUtils.cpp`
- Purpose: implements filter evaluation for instrumentation opportunities, letting JSON config selectively enable instrumentation using a small expression language.
- `FilterEvaluator` supports `&&`, `||`, parentheses, integer comparisons (`== != < > <= >=`), string comparisons, pointer null checks, and string `.startswith("...")`.
- `evaluateFilter()` populates constant property tables by calling enabled `IRTArg` getters, classifies dynamic/non-constant properties by type, and conservatively treats dynamic values as passing while still validating filter syntax.
- Dependencies: `InstrumentationOpportunity`, `InstrumentationConfig`, `InstrumentorIRBuilderTy`, LLVM diagnostics, and `Expected`/`Error` utilities.
- Integration role: opportunity implementations can call this helper before emitting IR, allowing static property-based pruning without hardcoding filters in the pass.
- Risks/study notes: behavior is deliberately conservative. Non-constant values mostly cause the filter to pass, so filters are best at excluding based on compile-time-known metadata, not proving dynamic conditions false. The parser is hand-written and position-based, so malformed expressions are diagnosed precisely.
