# Research: sources/llvm-project/mlir/include/mlir/IR/OpBase.td

## Purpose
`OpBase.td` defines the core TableGen vocabulary for MLIR operation definitions. It supplies operation traits, region and successor constraints, builder declarations, operand/result variable records, documentation grouping, the base `Op` record, and common multi-operand/result type predicates used by ODS verifiers.

## Important APIs/Data Structures
- Trait wrappers include `NativeOpTrait`, `ParamNativeOpTrait`, `GenInternalOpTrait`, and `PredOpTrait`, each carrying optional dependent traits.
- Common traits include `AffineScope`, `AutomaticAllocationScope`, `Commutative`, `Idempotent`, `Involution`, `ConstantLike`, `IsolatedFromAbove`, `Terminator`, `Elementwise`, `Scalarizable`, `Vectorizable`, `Tensorizable`, `SingleBlock`, `SingleBlockImplicitTerminator`, `NoTerminator`, parent/ancestor traits, variadic segment traits, and `NoRegionArguments`.
- `Successor`, `AnySuccessor`, `VariadicSuccessor`, `Region`, `AnyRegion`, `SizedRegion`, `MinSizedRegion`, `MaxSizedRegion`, and `VariadicRegion` describe operation CFG edges and nested regions.
- `OpBuilder` and `DeprecatedOpBuilder` describe generated custom builder signatures and bodies.
- `OpVariable`, `Arg`, and `Res` define operands, attributes, and results with constraints and decorators.
- `Op<Dialect, mnemonic, traits>` is the base operation record with dialect, name, namespace, summary, description, arguments, results, regions, successors, builders, assembly format flags, verifiers, canonicalization/folding flags, property bytecode option, traits, and extra class code.
- Predicate helpers include `AllTypesMatch`, `AllElementTypesMatch`, `AllRanksMatch`, `AllShapesMatch`, `TypesMatchWith`, `InputMatchesTypes`, `InputAddressIsCombinationOf`, and several indexed operand/result type checks.

## Control Flow
Dialect authors instantiate `Op` records and fill fields such as arguments, results, traits, builders, assembly format, and verifier flags. ODS TableGen backends consume the records to generate C++ op classes, builders, parsers, printers, accessors, verifiers, canonicalization declarations, folder hooks, and documentation. Trait records expand into generated trait lists and verifier dependencies. Predicate traits expand into C++ expressions over named operands/results or indexed operation values.

## Dependencies
The file includes `Constraints.td`, `DialectBase.td`, `Interfaces.td`, `Properties.td`, `Traits.td`, `Utils.td`, and `AttrTypeBase.td`. Generated predicates reference MLIR C++ utilities such as `ShapedType`, `getElementTypeOrSelf`, `OpTrait::util::getBroadcastedType`, LLVM range helpers, and operation accessors.

## Integration Points
`OpBase.td` is foundational for almost every MLIR dialect definition. Other ODS files import it to define operations, interfaces, traits, attributes, properties, and assembly behavior. The generated output integrates with `OpDefinition.h`, verifier infrastructure, parser/printer infrastructure, canonicalization and folding passes, bytecode property handling, and generated documentation.

## Risks
Many fields are raw C++ snippets or strings, so malformed builders, predicates, extra declarations, or assembly formats fail during generated C++ compilation rather than at TableGen parse time. Trait dependency ordering matters for verifier correctness. Segment-size traits require correctly named and shaped attributes. Predicate helpers often assume named values are non-variadic or shaped; using them outside their preconditions can generate invalid or misleading verifiers.

## Test/Build Signals
TableGen generation tests should catch malformed op records, region/successor constraints, and assembly format definitions. C++ compile tests catch invalid snippets, missing includes, and accessor/signature mismatches. Dialect tests should verify generated builders, custom/declarative parsing and printing, trait verification, region verification ordering, variadic segment attributes, folding/canonicalization declarations, property encoding flags, and common type predicate failures.
