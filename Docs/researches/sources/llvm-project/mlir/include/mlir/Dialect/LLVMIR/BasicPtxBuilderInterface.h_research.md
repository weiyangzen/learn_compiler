# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/BasicPtxBuilderInterface.h

## Purpose

`BasicPtxBuilderInterface.h` exposes the C++ side of the NVVM Basic PTX Builder interface. It supports lowering NVVM operations that implement the generated interface into LLVM inline assembly containing PTX.

## Important APIs and Data Structures

- `NVVM::PTXRegisterMod` distinguishes read, write, and read-write PTX register operands.
- `operator<<` prints `PTXRegisterMod` values for diagnostics/debugging.
- `BasicPtxBuilderInterface.h.inc` provides generated interface declarations.
- `NVVM::PtxBuilder` owns an interface op, a `PatternRewriter`, PTX operands, constraint strings, register modifiers, and mapping flags.
- `PtxBuilder::insertValue`, `build`, and `buildAndReplaceOp` construct or replace with `LLVM::InlineAsmOp`.
- `countPlaceholderNumbers` scans PTX code for read/write placeholder numbering.

## Control Flow

A conversion pattern constructs `PtxBuilder` from an operation implementing `BasicPtxBuilderInterface`, inserts result and operand values with register modifiers, then calls `build` or `buildAndReplaceOp`. The builder maps PTX placeholders and constraints to LLVM inline assembly operands and emits an `LLVM::InlineAsmOp`.

## Dependencies

The header depends on `LLVMDialect.h`, builtin attributes, pattern rewriting, MLIR values, and LLVM logical results. It also depends on the generated op-interface declarations produced from `BasicPtxBuilderInterface.td`.

## Integration Points

The interface is used by the NVVM-to-LLVM conversion path. NVVM ops implementing the interface provide PTX strings, predicate handling, side-effect information, and operand/register mapping through generated methods.

## Risks

Register modifier handling must correctly emulate read-write semantics even when LLVM inline assembly lacks native support for a PTX-style read-write modifier. Placeholder counting and manual register mapping must stay synchronized with `getPtx()` strings, or generated inline assembly can bind operands incorrectly.

## Test and Build Signals

Build signals include generated `BasicPtxBuilderInterface.h.inc` availability and compilation of NVVM conversion code. Test signals include lowering interface-implementing NVVM ops to `llvm.inline_asm`, correct constraints for read/write/read-write operands, predicate handling, side-effect flags, and placeholder numbering diagnostics.
