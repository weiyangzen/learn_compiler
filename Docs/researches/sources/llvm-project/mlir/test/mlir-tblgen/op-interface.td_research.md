# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-interface.td

## Purpose
This file validates MLIR TableGen generation for operation interfaces, inherited interfaces, declared interface methods on ops, verification traits, and generated interface documentation.

## Important APIs/Data Structures
The file defines several `OpInterface` records: `ExtraClassOfInterface`, `ExtraShardDeclsInterface`, `TestInheritanceMultiBaseInterface`, `TestInheritanceBaseInterface`, `TestInheritanceMiddleBaseInterface`, `TestInheritanceZDerivedInterface`, `TestOpInterface`, `TestOpInterfaceVerify`, and `TestOpInterfaceVerifyRegion`. It also defines `TestDialect` and operations using interface traits, including `DeclareOpInterfaceMethods<TestOpInterface>`.

## Control Flow
Generation happens in several modes: interface declarations, interface definitions, op declarations, and interface docs. The checks verify `classof` dispatch through `extraClassOf`, shared declarations remapped through `$_op`, inherited concept lookup and forwarding, method declarations and default bodies, trait verification functions, and generated op method exposure.

## Dependencies
The file includes `mlir/IR/OpBase.td`. It depends on TableGen interface model generation, operation trait emission, C++ concept/model classes, and the docs generator for op interfaces.

## Integration Points
This test sits at the contract between TableGen interface definitions and generated C++ APIs used by dialect operations. It also validates documentation generation, making it relevant to both compiled dialect code and generated reference docs.

## Risks
The generated C++ layout and method ordering are heavily checked. Refactoring interface internals can require updating expected text even if public behavior is unchanged. Inherited-interface checks are particularly important because missed base registration would become a runtime interface-cast failure.

## Test/Build Signals
Run lines cover `-gen-op-interface-decls`, `-gen-op-interface-defs`, `-gen-op-decls`, and `-gen-op-interface-docs`, each with a distinct FileCheck prefix. Passing means all interface generation paths agree on declarations, implementations, op integration, and docs.
