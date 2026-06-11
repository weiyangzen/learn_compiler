# Research: sources/llvm-project/llvm/unittests/Analysis/TFUtilsTest.cpp

Source group: `group-007229-10582b58f39a`
Grouped report: `Docs/researches/groups/group-007229-10582b58f39a_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/TFUtilsTest.cpp`
- Purpose: behavioral tests for TensorFlow-backed LLVM model evaluation utilities, covering model loading, tensor I/O, shape validation, unsupported extra features, and missing-feature rejection.
- Important symbols:
  - `getModelPath()` resolves a test SavedModel directory `ir2native_x86_64_model` relative to the unit-test binary.
  - `TFModelEvaluator` is tested for offline inference (`isValid`, `getInput`, `evaluate`, `getTensorValue`, `getUntypedTensorValue`).
  - `ModelUnderTrainingRunner` is tested for training/instrumentation-side invocation with extra unsupported features still present in the declared input set.
  - `TensorSpec::createSpec<T>()` defines model input/output schema.
- Dependencies/configuration: depends on `TFUtils`, `ModelUnderTrainingRunner`, `TensorSpec`, test-support helpers for input-file discovery, and an external model artifact shipped with tests.
- Integration role: validates the ML plumbing used by LLVM’s ML-driven optimizations, especially contract matching between declared tensor specs and the SavedModel signature.
- Risks:
  - Tests are tightly coupled to the external model’s signature and behavior: exact tensor names, shape `{1,214}`, output name `StatefulPartitionedCall`, and expected output value `80`.
  - Path resolution depends on test data layout in the source tree; moving the model or renaming signatures breaks tests immediately.
  - `UnsupportedFeature` demonstrates permissive handling of extra declared inputs, which is useful but easy to misread as general feature-schema validation.
- Study notes: `LoadAndExecuteTest` shows the full happy path; `EvalError` and `MissingFeature` define the failure envelope for shape/spec mismatches.
