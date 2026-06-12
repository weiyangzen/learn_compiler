# Research: sources/llvm-project/mlir/include/mlir/Dialect/LLVMIR/NVVMRequiresSMTraits.td

## Purpose
Declares the TableGen interface and parametric native traits used to mark NVVM dialect operations with required NVIDIA SM capabilities.

## Important APIs/data structures
- `RequiresSMInterface` is an `OpInterface` in `::mlir::NVVM` exposing `getRequiredMinSMVersion`.
- `NVVMRequiresSM<int minVersion>` encodes a base minimum SM as `minVersion * 10`.
- `NVVMRequiresSMa<list<int>>` encodes architecture-accelerated variants as `smVersion * 10 + 3`.
- `NVVMRequiresSMf<list<int>>` encodes family-specific variants as `smVersion * 10 + 2`.
- `NVVMRequiresSMaOrSMf` combines accelerated and family-specific requirement lists into one native trait parameter list.

## Control flow
TableGen expands these classes into C++ trait uses. An op author chooses the required trait class in the operation definition; the generated op class then inherits the native `NVVMRequiresSM` trait implementation from `NVVMRequiresSMTraits.h`.

## Dependencies
Includes `mlir/IR/OpBase.td` and `mlir/Dialect/LLVMIR/LLVMOpBase.td`. The declarations depend on the matching C++ trait and interface definitions emitted into `NVVMRequiresSMTraits.h.inc`.

## Integration points
This file is the TableGen front end for attaching `RequiresSMInterface` to NVVM ops. Its encodings must remain synchronized with `NVVMCheckSMVersion` in the C++ header.

## Risks
The encoded constants are string-built at TableGen time, so any change to suffix encoding must be mirrored in both TableGen and C++. Mixed `a`/`f` lists rely on concatenating two generated lists; an empty list or ordering mistake could change compatibility reporting for an op.

## Test/build signals
TableGen generation of the interface header is the primary build signal. Parser, verifier, or target compatibility tests for NVVM ops with base, `a`, `f`, and mixed requirements would exercise this file indirectly.
