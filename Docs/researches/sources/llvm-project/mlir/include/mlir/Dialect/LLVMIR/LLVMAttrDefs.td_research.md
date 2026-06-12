# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/LLVMAttrDefs.td

## Purpose

`LLVMAttrDefs.td` defines LLVM dialect attributes. It models LLVM IR metadata, debug information, target information, memory effects, aliasing, TBAA, module flags, constants folded from LLVM ops, and wrapper attributes for enum-backed concepts.

## Important APIs and Data Structures

- `LLVM_Attr` is the local base for attributes in `LLVM_Dialect`.
- Core wrappers include address spaces, calling convention, comdat, linkage, frame pointer, tail call kind, unwind table kind, undef/poison/zero, block address, and DSO-local-equivalent attributes.
- Loop metadata includes vectorize, interleave, unroll, LICM, distribute, pipeline, peeled, unswitch, and `LoopAnnotationAttr`.
- Debug-info attributes include DI expression, file, compile unit, composite/derived/basic types, subprogram, variables, scopes, labels, modules, namespaces, subranges, and annotations.
- Memory and aliasing attributes include memory effects, alias scope domains/scopes, access groups, TBAA nodes/tags, MMRA tags, constant ranges, dereferenceable metadata, and generic metadata nodes.
- Target attributes include target features and target triple/chip/features records.

## Control Flow

TableGen turns these records into generated attribute classes, parsers, printers, builders, verifiers, and mnemonic aliases. Many attributes use structured assembly formats. Recursive debug-info attributes implement `LLVM_DIRecursiveTypeAttrInterface`, and target/address-space attributes implement query interfaces for data layout and target metadata.

## Dependencies

The file includes the LLVM dialect, LLVM interfaces, pointer memory-space interfaces, attribute/type base support, common constraints, and data layout interfaces. It also references enum and property types defined through LLVM enum TableGen output.

## Integration Points

Generated attributes are included through `LLVMAttrs.h`, used by LLVM dialect ops, LLVM IR import/export, bytecode encoding, debug-info translation, alias analysis metadata, and target-specific lowering. Some attributes are referenced by `LLVMDialect.td` as known operation, function, parameter, or module attributes.

## Risks

The file encodes compatibility with LLVM IR metadata and enum concepts; parameter order, assembly formats, and builder behavior affect textual IR, bytecode, and conversion. Recursive debug-info attributes require careful `recId` and `rec-self` handling. Alias/TBAA/MMRA metadata must preserve graph identity and distinctness.

## Test and Build Signals

Build signals include successful generation of `LLVMOpsAttrDefs.h.inc` and `.cpp.inc`. Test signals include parsing/printing each major attribute family, verifier coverage for custom attributes, LLVM IR import/export round trips for debug and metadata, bytecode round trips for supported attributes, and data layout queries for target features/targets.
