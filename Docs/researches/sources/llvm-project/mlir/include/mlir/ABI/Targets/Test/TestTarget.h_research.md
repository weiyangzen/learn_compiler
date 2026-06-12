# Research: sources/llvm-project/mlir/include/mlir/ABI/Targets/Test/TestTarget.h

## Purpose
This header declares a predictable test ABI target and a parser for injecting arbitrary ABI classifications from MLIR attributes. It exists to exercise ABI rewrite infrastructure without depending on a real platform ABI.

## Important APIs/Data Structures
`test::classify` classifies argument and return types using deterministic test rules and returns `FunctionClassification`. `test::parseClassificationAttr` parses a `DictionaryAttr` schema into `FunctionClassification`, reporting errors through an `InFlightDiagnostic` callback. The documented schema covers `return`, `args`, and per-value `kind` dictionaries with keys for direct, extend, indirect, ignore, and expand classifications.

## Control Flow
Tests can either call `classify` for predictable target-derived classification or attach a dictionary attribute and call `parseClassificationAttr` to recover injected classifications. Parse failures return `std::nullopt` and emit diagnostics.

## Dependencies
It depends on `ABIRewriteContext.h`, MLIR built-in attributes, diagnostics, data layout interfaces, and LLVM error support. It uses `ArrayRef<Type>`, `DictionaryAttr`, `function_ref`, and `std::optional`.

## Integration Points
The test target integrates with ABI rewrite tests and classification-injection drivers. It allows rewriter behavior to be tested for classification shapes not necessarily produced by the test target itself.

## Risks
The target intentionally is not a substitute for real ABIInfo testing. The parser rejects unknown keys, which is useful for schema hygiene but can break tests when schema evolution is not coordinated. Attribute-driven type and alignment fields must match the expected kind-specific requirements.

## Test/Build Signals
Tests should cover every classification kind through both `classify` and injected attributes, validate defaults such as `can_flatten` and `byval`, and verify diagnostics for missing required keys, unknown keys, and invalid kinds.
