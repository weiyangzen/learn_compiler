# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-format-invalid.td

## Purpose
This TableGen test is the negative counterpart for MLIR declarative operation assembly format parsing. It intentionally defines invalid `assemblyFormat` strings and checks that `mlir-tblgen -gen-op-decls` emits precise diagnostics while `-asmformat-error-is-fatal=false` allows all cases to be reported through FileCheck.

## Important APIs/Data Structures
The file defines `TestDialect` and `TestFormat_Op<string fmt, list<Trait> traits>` as a minimal operation wrapper over `Op<TestDialect, "format_op">`. The substantive inputs are malformed uses of format directives such as `attr-dict`, `custom`, `functional-type`, `operands`, `ref`, `regions`, `results`, `successors`, `type`, `oilist`, optional groups, string literals, and variables. Several operations also use `Arguments`, `Results`, `successors`, and `regions` clauses to drive coverage and binding diagnostics.

## Control Flow
There is no runtime control flow; the test flow is declarative. `mlir-tblgen` parses each operation definition, attempts to validate the declarative format, and emits errors checked immediately before the offending definition. Later cases depend on earlier parser state concepts such as already-bound variables, type binding overlap, and missing coverage for operands/results/successors.

## Dependencies
The file includes `mlir/IR/OpBase.td` and `mlir/Interfaces/InferTypeOpInterface.td`. It depends on built-in constraints such as `I64`, `I64Attr`, `AnyMemRef`, `Optional`, `Variadic`, `OptionalAttr`, `AttrSizedOperandSegments`, and traits like `SameOperandsAndResultType` indirectly through the included TableGen definitions.

## Integration Points
This test exercises the tblgen assembly-format parser and verifier used by generated operation declarations. The diagnostics are part of the developer-facing contract for dialect authors, especially around custom directive parameters, optional group anchors, ambiguity after `attr-dict`, and format coverage suggestions.

## Risks
The checks are tightly coupled to diagnostic wording and order, so legitimate diagnostic refactors can require broad updates. Because many definitions reuse the same operation mnemonic through `TestFormat_Op`, failures generally indicate parser or verifier behavior rather than generated C++ runtime behavior.

## Test/Build Signals
The run line is `mlir-tblgen -gen-op-decls -asmformat-error-is-fatal=false -I %S/../../include %s -o=%t 2>&1 | FileCheck %s`. Passing means each invalid format produces the expected error or note and the full file remains parseable enough for nonfatal diagnostic collection.
