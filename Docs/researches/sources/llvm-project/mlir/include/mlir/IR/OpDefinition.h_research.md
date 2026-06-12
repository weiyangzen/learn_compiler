# Research: sources/llvm-project/mlir/include/mlir/IR/OpDefinition.h

## Purpose

`OpDefinition.h` declares the CRTP framework used to define concrete MLIR operation wrapper classes. It provides `OpState`, `Op`, `OpInterface`, `OpFoldResult`, operation properties selection, parser tri-state support, and a large set of reusable `OpTrait` templates that attach verification, folding, and convenience APIs to operations.

## Important APIs/Data Structures

- `OptionalParseResult` is a tri-state parse result: no value means optional syntax was absent, while a present `ParseResult` records success or real parse failure.
- `impl::ensureRegionTerminator` declares out-of-line helpers that add an implicit terminator to a single-block region.
- `EmptyProperties` and `PropertiesSelector` provide the default operation properties type and detect `Op::Properties` definitions.
- `OpState` is the non-template operation wrapper containing an `Operation *`. It provides conversion to `Operation *`, `operator->`, context/location/printing/diagnostic helpers, walk forwarding, default parse/print hooks, default verifier hooks, and generic property parse/print helpers.
- `OpFoldResult` is a `PointerUnion<Attribute, Value>` used to return either constant attributes or SSA values from folding.
- `OpTrait::TraitBase` gives traits access to the underlying `Operation`.
- Operand traits include `ZeroOperands`, `OneOperand`, `NOperands<N>::Impl`, `AtLeastNOperands<N>::Impl`, and `VariadicOperands`, with shared multi-operand accessors.
- Region traits include `ZeroRegions`, `OneRegion`, `NRegions<N>::Impl`, `AtLeastNRegions<N>::Impl`, `VariadicRegions`, `SingleBlock`, `SingleBlockImplicitTerminator<TerminatorOpType>::Impl`, and `NoTerminator`.
- Result traits include `ZeroResults`, `OneResult`, `OneTypedResult<ResultType>::Impl`, `NResults<N>::Impl`, `AtLeastNResults<N>::Impl`, and `VariadicResults`.
- Successor and terminator traits include `IsTerminator`, `ZeroSuccessors`, `OneSuccessor`, `NSuccessors<N>::Impl`, `AtLeastNSuccessors<N>::Impl`, and `VariadicSuccessors`.
- Semantic verifier/folding traits include same-shape/type traits, bool/float/signless integer result/operand traits, `IsCommutative`, `IsInvolution`, `IsIdempotent`, `ConstantLike`, `IsIsolatedFromAbove`, `AffineScope`, `AutomaticAllocationScope`, `HasParent`, `HasAncestor`, `AttrSizedOperandSegments`, `AttrSizedResultSegments`, `NoRegionArguments`, `MemRefsNormalizable`, `Elementwise`, `Scalarizable`, `Vectorizable`, and `Tensorizable`.
- `op_definition_impl` contains SFINAE-based trait folding and verification dispatch helpers.
- `Op<ConcreteType, Traits...>` is the main CRTP operation base. It implements `classof`, cloning, pointer-like support, interface attachment, property conversion/hash hooks, fold hook selection, print hook selection, verification hook selection, and property parse/print helpers.
- `OpInterface<ConcreteType, Traits>` adapts MLIR interface dispatch to `Operation *`, including registered operation lookup and dialect fallback.
- LLVM `DenseMapInfo` specialization lets `OpState`-derived wrappers be used as DenseMap keys.

## Control Flow

Concrete operation classes inherit from `Op<ConcreteOp, Traits...>`. Static registration machinery obtains hook functions from `Op`, including folding, trait lookup, custom printing, default attribute population, and verification. Runtime `Operation *` values are cast to concrete wrappers through `classof`, which requires registered operation information and checks the concrete type ID.

Verification flows in two phases. `verifyInvariants` first runs trait verifiers through `op_definition_impl::verifyTraits<Traits...>` and then calls the concrete op's `verify` hook. `verifyRegionInvariants` similarly runs region trait verifiers and then `verifyRegions`. `OpInvariants` exists so generated code can place core invariant verification in the intended ordering relative to other traits.

Folding dispatch prefers concrete op fold methods when present. Single-result operations may return one `OpFoldResult`; multi-result or generalized folds fill a result vector. If the concrete fold fails or only mutates in place, trait fold hooks such as commutative, involution, or idempotent folding are attempted. If no concrete fold exists, only trait folding is attempted.

Printing dispatch checks whether the concrete op has a `print(OpAsmPrinter &)` method. If present, it prints the op name through `OpState::printOpName` and invokes the custom printer; otherwise it falls back to dialect or generic printing through `OpState::print`.

Properties flow through `PropertiesSelector` and `Op::InferredProperties`. For ops without properties, `getProperties` returns a stable singleton `EmptyProperties`. For ops with properties, it type-casts the operation's property storage. Property parsing prefers a free `parseProperties` function found by ADL and otherwise parses a generic property dictionary, then calls generated `setPropertiesFromParsedAttr`.

Trait APIs are mixed into concrete ops as base classes. Structural traits both verify counts and provide narrowed accessors, such as `getOperand()` for `OneOperand`, `getRegion()` for `OneRegion`, or `getSuccessor()` for `OneSuccessor`.

## Dependencies

This header depends on `Dialect.h`, `ODSSupport.h`, `Operation.h`, and LLVM pointer-like traits, plus `<optional>` and `<type_traits>`. It references parser/printer types declared elsewhere (`OpAsmParser`, `OpAsmPrinter`, `AsmState`, `OpPrintingFlags`), rewrite infrastructure (`RewritePatternSet`), builders (`Builder`, `OpBuilder`, `ImplicitLocOpBuilder`), diagnostics, attributes, types, regions, and values.

Many verifier and folding functions in `OpTrait::impl` are declared here but implemented out of line. The header also relies on MLIR interface machinery from `detail::Interface`, dialect extension checks, `RegisteredOperationName`, and type IDs.

## Integration Points

- Concrete dialect operations generated or handwritten from ODS inherit from `Op` and choose traits to expose APIs and invariants.
- `RegisteredOperationName` uses `Op`'s private hook builders to register fold, print, verify, trait, default-attribute, interface, and property behavior.
- `Operation.h` supplies the underlying storage and mutation behavior that `OpState` and traits forward to.
- `OpImplementation.h` supplies `OpAsmParser` and `OpAsmPrinter` used by parse/print hooks and property parsing/printing.
- Dialect interfaces can be attached with `attachInterface`, and `OpInterface` retrieves concrete, registered, or dialect-provided models.
- ODS-generated properties integrate through free functions such as `setPropertiesFromAttribute`, `getPropertiesAsAttribute`, `computeHash`, `parseProperties`, `printProperties`, and `setPropertiesFromParsedAttr`.

## Risks

- Concrete `Op` classes must not add data members; `verifyInvariants` and `verifyRegionInvariants` statically check wrapper size.
- `classof` depends on operation registration. In debug builds, matching the operation name without registration is fatal.
- Trait ordering matters. Some traits rely on other traits via `static_assert`, such as `Scalarizable` requiring `Elementwise`, and `IsIdempotent` requiring one result, one or two operands, and same operand/result type.
- Single-result fold hooks assert that the operation has `OneResult`; implementing the wrong fold signature for an operation shape can produce incorrect dispatch.
- Property support depends on ADL-discovered free functions or generated methods. Missing functions surface as compile errors or parse/print fallback behavior that may not preserve custom syntax.
- `SingleBlockImplicitTerminator` builds terminators without relying on full `OpBuilder` APIs in the helper, so terminator types must support the expected `build` path.
- Segment-size traits verify attributes named exactly `operandSegmentSizes` and `resultSegmentSizes`; changing generated names would break verification.

## Test/Build Signals

- Build coverage should include generated and handwritten ops with varied trait combinations, including zero/one/variadic operands, results, regions, and successors.
- Verification tests should cover trait failures, region trait failures, parent/ancestor constraints, segment-size attributes, elementwise constraints, isolated-from-above behavior, and implicit terminators.
- Folding tests should cover concrete single-result folds, generalized folds, FoldAdaptor folds, and trait-only folding.
- Parser/printer tests should cover custom and generic op forms, generic property dictionaries, ADL-based property parse/print functions, and fallback dialect printers/parsers.
- Interface tests should cover direct op interface attachment, wrong-target static assertions at compile time, registered interface lookup, and dialect fallback interfaces.
