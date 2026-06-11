# Research: sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorStubPrinter.cpp

Source group: `group-006648-39973d51f6db`
Grouped report: `Docs/researches/groups/group-006648-39973d51f6db_research.md`

## `sources/llvm-project/llvm/lib/Transforms/IPO/InstrumentorStubPrinter.cpp`
- Purpose: emits a C stub runtime implementing all enabled instrumentor callbacks, mainly for testing/prototyping instrumentation runtimes.
- `getAsCType()` and `getPrintfFormatString()` translate LLVM argument types/flags into simple C types and `printf` formats for integers, pointers, strings, floats, and doubles.
- `IRTCallDescription::createCSignature()` mirrors the runtime ABI logic from the main instrumentor, generating direct and/or indirect variants depending on `IRTArg` flags and replaceable-argument constraints.
- `createCBodies()` emits trivial `printf`-based bodies and returns either the replaced value or `0` when the runtime function is modeled as returning something.
- `printRuntimeStub()` writes a compilable C file with includes and one function body per enabled instrumentation opportunity.
- Integration role: called from `InstrumentorPass::run()` after config loading, using the active config to materialize an ABI-compatible stub file.
- Risks/study notes: type coverage is intentionally shallow. Unsupported LLVM types print as `<>`; this is suitable for scaffolding, not a complete production runtime generator.
