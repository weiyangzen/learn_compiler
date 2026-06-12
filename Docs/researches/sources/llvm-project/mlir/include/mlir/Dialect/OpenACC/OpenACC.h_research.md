# Research: sources/llvm-project/mlir/include/mlir/Dialect/OpenACC/OpenACC.h

## Purpose
Provides the public C++ header for the MLIR OpenACC dialect. It gathers generated dialect, enum, attribute, type, interface, and operation classes and declares helper functions for OpenACC data and compute constructs.

## Important APIs/data structures
Defines macro groups for data entry/exit/clause ops, compute constructs, and data constructs. Declares `OpenACCExecMapping`, helper functions such as `getVar`, `getVarPtr`, `getVarType`, `getAccVar`, `getBounds`, `getAsyncOperands`, `getDataClause`, `getDataOperands`, `getRecipe`, and attribute-name helpers. It also declares `RuntimeCounters` as a side-effect resource.

## Control flow
Most helpers are declarations for querying operation structure at runtime. Inline functions check pointer/mappable type interfaces and routine marker attributes. Generated includes expose the actual dialect operations and attributes.

## Dependencies
Depends on OpenACC variable info, generated OpenACC dialect files, Arith, GPU, OpenACCMP common interfaces, builtin/IR facilities, control-flow/loop/side-effect interfaces, symbol table support, pattern matching, and variants.

## Integration points
Used by OpenACC analyses, transformations, lowering, and verification code. Helper macros and query functions provide common classification and access paths for data clauses and compute/data regions.

## Risks
Macro operation groups must remain aligned with generated op names and OpenACC semantics. Helper functions returning empty values or optional attributes must be handled carefully by callers. Attribute-name helpers form cross-pass contracts.

## Test/build signals
Compilation validates generated include order and helper declarations. Dialect parser/printer, verifier, data-clause utility, routine-attribute, and side-effect tests are relevant signals.
