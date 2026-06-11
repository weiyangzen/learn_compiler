# Research: sources/llvm-project/llvm/unittests/Analysis/MLModelRunnerTest.cpp

Source group: `group-007228-0f7e6e719d23`
Grouped report: `Docs/researches/groups/group-007228-0f7e6e719d23_research.md`

## `sources/llvm-project/llvm/unittests/Analysis/MLModelRunnerTest.cpp`
- Purpose: tests the model-runner abstractions used by LLVM ML-driven heuristics: inert tensor storage, embedded/AOT inference, composed-model selection, and interactive FIFO-based inference.
- Important symbols: mock AOT model classes `MockAOTModelBase`, `AdditionAOTModel`, `DiffAOTModel`, `ComposedAOTModel`; helper `makeOptions()` sets `EmbeddedModelRunnerOptions::setFeedPrefix("prefix_")`. Test targets include `NoInferenceModelRunner`, `ReleaseModeModelRunner`, and `InteractiveModelRunner`.
- Dependencies/configuration: uses `TensorSpec` shape/type descriptions, LLVM diagnostics, MD5 hashing for `model_selector`, JSON protocol parsing, binary tensor IO over FIFOs, and `LLVM_ON_UNIX` gating for the interactive test.
- Integration role: this is effectively ABI-contract testing for generated model evaluators. It checks name-to-arg mapping, tensor layout stability, selector prepopulation, error surfacing through diagnostics, and the exact host/compiler exchange format for interactive mode.
- Risks: selector handling is intentionally strict and death-test based; failures depend on diagnostic wording. The interactive test is timing/order sensitive because both sides must open FIFOs in the right order and exchange raw bytes plus newline-delimited JSON.
- Study notes: `ComposedAOTModel` shows the expected multi-model embedding pattern: a selector tensor decides which submodel’s argument/result mapping is active, and the runner must initialize that selector before later tensor lookups.
