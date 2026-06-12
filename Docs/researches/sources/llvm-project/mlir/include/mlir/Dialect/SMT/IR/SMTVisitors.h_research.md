# Research: sources/llvm-project/mlir/include/mlir/Dialect/SMT/IR/SMTVisitors.h

## Purpose
This header defines CRTP visitor helpers for SMT dialect operations and types. It gives downstream code a centralized dispatch mechanism over known SMT nodes without writing repeated `dyn_cast` chains.

## Important APIs/Data Structures
`SMTOpVisitor<ConcreteType, ResultType, ExtraArgs...>` dispatches `Operation *` through `llvm::TypeSwitch` to generated SMT op classes. It covers constants, bit-vector ops, integer ops, core solver and boolean ops, array ops, quantifiers, and `YieldOp`. `SMTTypeVisitor<ConcreteType, ResultType, ExtraArgs...>` dispatches `Type` values over SMT type classes. Both visitors provide `visitUnhandled...` fallback methods and macro-generated forwarding methods from concrete op/type classes to kind-specific callbacks.

## Control Flow
The control flow is a `TypeSwitch` dispatch. If the operation or type is recognized, the visitor calls `ConcreteType::visitSMTOp` or `ConcreteType::visitSMTType`, which then forwards to `visitUnhandled...` by default unless the concrete visitor implements a more specific callback. Unknown SMT operations emit an op error and abort; unknown SMT types abort.

## Dependencies
The header includes `SMTOps.h` for generated op classes and `llvm/ADT/TypeSwitch.h` for dispatch. It relies on the generated SMT type and op classes being visible through `SMTOps.h` and its included type headers.

## Integration Points
Translations, analyses, pretty-printers, and solver exporters can inherit from these visitors to handle SMT IR uniformly. The visitor must be kept in sync with all operation definitions; listed array ops show that the visitor is intended to span the full dialect, not only the files in this work item. Type visitors connect to the generated classes from `SMTTypes.td`.

## Risks
The main maintenance risk is drift: new SMT ops or types must be added to the dispatch list and macro forwarding list or they will fall into invalid/unhandled paths. `visitInvalidSMTOp` aborts after emitting an error, so accidentally dispatching a legal but unlisted op can hard-fail tools. The type visitor has a suspicious handler declaration for `IntegerType` while dispatch cases include `IntType`; this should be checked against generated names to avoid a dead or uncompilable handler.

## Test/Build Signals
Build success validates that all listed operation and type class names exist. Unit tests for a concrete visitor should exercise at least one op from each family and verify fallback behavior. Adding a new SMT op should include a compile-time or traversal test that confirms visitor coverage.
