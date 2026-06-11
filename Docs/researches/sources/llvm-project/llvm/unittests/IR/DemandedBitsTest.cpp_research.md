# Research: sources/llvm-project/llvm/unittests/IR/DemandedBitsTest.cpp

Source group: `group-007247-b02021be6070`
Grouped report: `Docs/researches/groups/group-007247-b02021be6070_research.md`

## `sources/llvm-project/llvm/unittests/IR/DemandedBitsTest.cpp`
Purpose: exhaustive property tests for demanded-bits propagation on binary arithmetic, currently addition and subtraction.

Important symbols/configuration: templated `TestBinOpExhaustive`; `DemandedBits::determineLiveOperandBitsAdd/Sub`; helpers from `KnownBitsTest.h` such as `ForeachKnownBits` and `ForeachNumInKnownBits`; 4-bit exhaustive search space.

Dependencies: demanded-bits analysis, `KnownBits`, `APInt`, custom test utilities from `../Support/KnownBitsTest.h`.

Integration role: validates that demanded-bit transfer functions are conservative and stable under redaction of irrelevant known bits, which matters for bit-tracking optimizations and simplifications.

Risks: exhaustive tests are intentionally tiny-width only; they prove transfer-function logic patterns, not performance or large-width corner cases. The “redacted known bits should not matter” check is a strong contract that can break if propagation starts depending on accidentally irrelevant facts.

Study notes: the reference condition is `EvalFn(Value1, Value2) & AOut == EvalFn(Value1 & AB1, Value2 & AB2) & AOut`. That is the core demanded-bits invariant.
