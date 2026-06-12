# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/intrinsic-prefer-unregistered.ll

## Purpose
This test verifies that the importer can prefer generic unregistered intrinsic calls even for intrinsics that may otherwise have known handling.

## Important APIs/Data Structures
It uses a lifetime intrinsic scenario and runs with `-prefer-unregistered-intrinsics`, expecting intrinsic calls to be represented through the generic MLIR LLVM intrinsic-call path.

## Control Flow
The test function is minimal and exists to contain the intrinsic call sequence.

## Dependencies
It depends on `mlir-translate -import-llvm -prefer-unregistered-intrinsics`, FileCheck, and importer option handling for intrinsic dispatch.

## Integration Points
The option is useful when clients want textual preservation or when registered intrinsic support is incomplete. It routes intrinsic import through a more generic representation.

## Risks
Preferring unregistered forms can lose structured semantics, but failing to honor the option reduces importer configurability. Known intrinsics must not bypass the requested generic path.

## Test/Build Signals
FileCheck confirms the function imports under the option and emits the expected intrinsic representation.
