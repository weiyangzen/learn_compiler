# Research: sources/llvm-project/mlir/include/mlir/IR/Interfaces.td

## Purpose
`Interfaces.td` defines the TableGen schema for MLIR interfaces on operations, attributes, types, and dialects. It lets dialect authors describe C++ interface classes, traits, interface methods, default implementations, verification hooks, base interfaces, and generated method declarations in ODS.

## Important APIs/Data Structures
- `InterfaceTrait` wraps the generated `Interface::Trait` symbol so TableGen traits can refer to C++ interfaces naturally.
- `OpInterfaceTrait` adds verifier code, `verifyWithRegions`, and dependent trait ordering for operation interfaces.
- `InterfaceMethod`, `StaticInterfaceMethod`, `PureVirtualInterfaceMethod`, and `InterfaceMethodDeclaration` describe generated interface methods, signatures, bodies, and defaults.
- `Interface` is the base record carrying description, C++ class name, namespace, methods, extra declarations, optional `extraClassOf`, and base interfaces.
- `AttrInterface`, `OpInterface`, `TypeInterface`, and `DialectInterface` specialize `Interface` for different MLIR entity kinds.
- `DeclareInterfaceMethods` and its attr/op/type variants request declarations on concrete generated entities for selected or all interface methods.

## Control Flow
ODS definitions instantiate interface records, populate method lists, and attach the interface trait to concrete ops, attrs, types, or dialects. TableGen backends read these records to generate interface classes, model/trait glue, method forwarding, optional defaults, classof logic, and verifier ordering. Concrete entities can request generated method declarations so implementations can live in handwritten C++.

## Dependencies
The file includes `mlir/IR/AttrTypeBase.td`, `mlir/IR/Constraints.td`, and `mlir/IR/Traits.td`. It depends on ODS primitives such as `NativeTrait`, `Attr`, `Type`, `CPred`, `Trait`, and TableGen DAG argument descriptions.

## Integration Points
Interfaces defined here underpin many MLIR extension points, including op interfaces, type interfaces, attribute interfaces, and dialect interfaces. Generated code integrates with LLVM-style `isa`/`cast`, trait-based operation verification, ODS-generated concrete classes, and dialect-level hooks. Other TableGen files in this group, such as `OpAsmInterface.td` and `OpAsmDialectInterface.td`, build directly on these records.

## Risks
Method signatures are strings and DAGs passed through to generated C++, so type or namespace mistakes fail later at C++ compile time. `extraClassOf` can make interface support depend on runtime state, which is powerful but can obscure whether an entity truly implements an interface. Incorrect `dependentTraits` or `verifyWithRegions` settings can cause verifiers to run before required invariants are established.

## Test/Build Signals
TableGen generation failures catch malformed records. C++ compile failures catch invalid method signatures, missing overrides, and namespace mistakes. Interface tests should cover default method dispatch, pure virtual implementation requirements, generated declarations, verifier ordering, `extraClassOf` behavior, and base-interface inheritance.
