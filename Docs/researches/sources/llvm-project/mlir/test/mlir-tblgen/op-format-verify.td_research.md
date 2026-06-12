# Research: sources/llvm-project/mlir/test/mlir-tblgen/op-format-verify.td

## Purpose
This negative/positive test targets declarative assembly format ambiguity detection, especially when an attribute is followed by a colon literal along one or more parse paths. It documents which patterns are rejected as ambiguous and which guarded optional-group layouts are accepted.

## Important APIs/Data Structures
The test uses the same `TestDialect` and `TestFormat_Op` scaffold as the other op-format files. The important data is the `assemblyFormat` strings for `AmbiguousTypeA` through `AmbiguousTypeQ`, plus valid counterexamples `ValidTypeA` through `ValidTypeD`. Inputs include `AnyAttr`, `OptionalAttr<AnyAttr>`, `Optional<I32>`, `AttrSizedOperandSegments`, successors, regions, and variadic successors/regions.

## Control Flow
`mlir-tblgen` walks each format and computes whether an attribute parse may be confused with a type-colon syntax that follows. Optional groups and else branches create multiple possible token paths; the test verifies diagnostics when a `:` can appear after an attribute without a sufficient guard. Valid cases demonstrate paths where optional-group guards prevent the ambiguity.

## Dependencies
The file includes `mlir/IR/OpBase.td`. It relies on the MLIR assembly format verifier's parser-state analysis and on TableGen definitions for optional operands, attributes, successors, and regions.

## Integration Points
This test protects the generated parser contract for custom assembly formats. It integrates with dialect authoring by ensuring ambiguous attribute/colon formats fail at tblgen time instead of producing confusing runtime parsers.

## Risks
The test is sensitive to the exact diagnostic wording `format ambiguity caused by ':' literal found after attribute`. A verifier implementation change that detects equivalent ambiguity through a different path may need updates. The file also contains complex optional-group examples that are easy to misread when modifying.

## Test/Build Signals
The run line invokes `mlir-tblgen -gen-op-decls -asmformat-error-is-fatal=false ... 2>&1 | FileCheck %s`. Passing means all ambiguous formats emit the expected error and all guarded examples after `CHECK-NOT: error` remain accepted.
