# Research: sources/llvm-project/llvm/unittests/SandboxIR/TypesTest.cpp

Source group: `group-007256-71b859ae3bee`
Grouped report: `Docs/researches/groups/group-007256-71b859ae3bee_research.md`

## `sources/llvm-project/llvm/unittests/SandboxIR/TypesTest.cpp`
- Purpose: validates SandboxIR type wrappers against LLVM type behavior, including predicates, factory helpers, scalar/vector/byte type conversions, and wrapper identity reuse through `sandboxir::Context`.
- Important symbols: `SandboxTypeTest` fixture; `sandboxir::Type` predicate coverage via `CHK` macro; specialized tests for `PointerType`, `ArrayType`, `StructType`, `VectorType`, `FixedVectorType`, `ScalableVectorType`, `IntegerType`, and custom `ByteType`.
- Dependencies: LLVM `Type`, `DataLayout`, constants, IR parser; SandboxIR `Context`, `Function`, and `Constant`; `SmallPtrSet` for `isSized()` visitation.
- Integration role: confirms SandboxIR type objects mirror LLVM type APIs and can be created/retrieved canonically from a context, which matters for any pass or IR transform using typed SandboxIR values.
- Risks: mainly API-parity tests, not ABI/layout tests; behavior depends on LLVM’s underlying type factories, so failures likely indicate wrapper drift rather than standalone logic bugs.
- Study notes: `ByteType` is the most SandboxIR-specific area here, including `getMask()`, byte/int conversion helpers, and `isByteTy(bitwidth)` checks.
