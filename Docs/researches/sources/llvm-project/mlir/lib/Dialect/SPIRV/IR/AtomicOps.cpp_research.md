# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/AtomicOps.cpp

## Purpose

`AtomicOps.cpp` implements shared verification for SPIR-V atomic update operations. It checks pointer pointee element categories and validates memory semantics attributes.

## Important APIs/data structures

- `verifyAtomicUpdateOp<AtomicOpTy, ExpectedElementType>()` is the core verifier template.
- `stringifyTypeName<IntegerType>()` and `stringifyTypeName<FloatType>()` produce diagnostic text.
- Verifier methods include `AtomicAndOp::verify()`, `AtomicIAddOp::verify()`, `EXTAtomicFAddOp::verify()`, `AtomicIDecrementOp::verify()`, `AtomicIIncrementOp::verify()`, `AtomicISubOp::verify()`, `AtomicOrOp::verify()`, `AtomicSMaxOp::verify()`, `AtomicSMinOp::verify()`, `AtomicUMaxOp::verify()`, `AtomicUMinOp::verify()`, and `AtomicXorOp::verify()`.

## Control Flow

Each atomic op verifier instantiates the shared template with the expected pointee type. The helper casts operand zero to `spirv::PointerType`, checks the pointee against the expected integer or float class, retrieves the operation-specific memory semantics attribute, and delegates semantic-mask validation to `verifyMemorySemantics()`.

## Dependencies

The file depends on generated SPIR-V ops, `SPIRVOpUtils.h`, `SPIRVParsingUtils.h`, SPIR-V attribute-name helpers, MLIR integer/float types, and SPIR-V `MemorySemanticsAttr`.

## Integration Points

This code backs generated atomic operation declarations in `MLIRSPIRVDialect`. It integrates with common SPIR-V memory semantics validation shared by other operation groups.

## Risks

The helper assumes ODS already enforced that operand zero is a SPIR-V pointer and that semantics attributes exist with operation-specific names. If ODS constraints change, unchecked casts or `.getValue()` calls could become unsafe. Atomic float add uses the extension operation but shares most integer-atomic semantics checks.

## Test/build signals

Tests should reject atomic integer ops on float pointees, float atomic add on integer pointees, invalid memory semantics masks, and missing/incorrect semantics attributes. Build signal is successful inclusion in the SPIR-V dialect library.
